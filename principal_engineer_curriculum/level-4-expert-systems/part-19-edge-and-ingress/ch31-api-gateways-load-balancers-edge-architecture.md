# Chapter 31 — API Gateways, Load Balancers, and Edge Architecture at Scale

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 31. Every term is explained again in these boxes, so you can read it on its own.

**Computer** — A machine that stores information and follows very precise written instructions to transform that information. Phones, laptops, and the big machines that run websites are all computers.
- *Analogy:* a tireless clerk who does exactly what an instruction sheet says.

**Program / application (app)** — A set of instructions that makes a computer do a particular job: a web browser, a banking app, the code behind an online shop. "Running" means the computer is currently carrying out those instructions.

**Server and client** — A *server* is a computer (or program) that waits for others to ask it for something and then answers. A *client* is the computer or program that asks. Your phone's shopping app is a client; the shop's computers that look up products are servers.
- *Analogy:* a restaurant. The customer (client) orders; the kitchen (server) prepares and returns the dish.

**Request and response** — A *request* is one message from a client that says "please do X" (for example "show me product number 42"). The *response* is the server's reply (the product data, or an error). Almost everything on the web is a request followed by a response.

**Network and the Internet** — A *network* is a group of computers connected so they can send each other messages. The *Internet* is the giant worldwide network of networks that connects almost everyone.
- *Analogy:* the postal system between all houses in the world.

**Traffic** — The total flow of requests and responses moving through a system, like cars on a road. "Heavy traffic" means many requests at once.

**API (Application Programming Interface)** — A menu of requests that one program offers to other programs, together with the rules for asking. A weather company might offer an API where you send "give me Tokyo's forecast" and get back the forecast.
- *Analogy:* a restaurant menu: it lists what you may order and how, without showing you the kitchen.

**Gateway** — A single doorway that all outside requests must pass through before reaching the inner parts of a system. An **API gateway** is such a doorway for an API: it checks who is calling, applies rules, and forwards the request to the right place.
- *Analogy:* a building's front desk. Every visitor signs in there; they cannot wander straight to the offices.

**Load balancer** — A traffic-director that spreads incoming requests across several identical servers so none is overloaded. ("Load" = the amount of work; "balancing" = sharing it evenly.)
- *Analogy:* a supermarket greeter pointing each shopper to the shortest checkout line.

**Edge** — The outermost part of a system, the part that touches the outside world first. Software at the "edge" (load balancers, gateways, caches) is the first thing every request meets.

**Architecture** — The overall plan of how the parts of a system are arranged and how they talk to each other, like the floor plan of a building.

**At scale** — Serving very large numbers of users or requests. Many things that work fine for 10 users break at 10 million, so "at scale" signals that we care about those harder problems.

**Difficulty: Advanced** — A label meaning the chapter goes into detail that even many working programmers do not know. It is normal to read hard parts twice.

**Importance ★★★★★** — A five-star rating (the maximum) meaning the curriculum considers this chapter essential.

**Estimated Reading Time: 4.5 hours** — How long the author thinks it takes to read carefully, including the code and diagrams.

</details>

> **Difficulty:** Advanced | **Importance:** ★★★★★ | **Estimated Reading Time:** 4.5 hours

---

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already understand before starting. This section lists earlier chapters of the curriculum. If you have not read them, the explanations below are enough to follow this chapter.

**Network layers** — Network communication is split into stacked jobs, called *layers*. The lowest layers worry about electrical signals and cables; middle layers about delivering data between computers; the top layers about the meaning of the data (such as a web page request). Each layer only talks to the one above and below it.
- *Analogy:* sending a parcel: you write the letter (top layer), put it in an envelope with an address (middle), and the postal trucks drive it (bottom).

**Packet** — A small chunk of data sent over a network. Big messages are cut into many packets, each carrying an address, and reassembled at the destination.

**Protocol** — An agreed set of rules for how computers talk, like the rules of a language. If both sides follow the same protocol, they understand each other.

**IP address** — A number that identifies a computer on a network, like a street address, e.g. `104.16.0.1`.

**Port** — A number (0 to 65535) that selects which program on a computer should receive a message, like an apartment number inside a building (the IP address). Web traffic uses port 80 (plain) or 443 (secure).

**TCP (Transmission Control Protocol)** — A protocol that sets up a reliable *connection* between two computers: data arrives complete and in order, and lost packets are re-sent. Setting up the connection takes a short back-and-forth called a *handshake*.
- *Analogy:* a phone call: you dial, the other side picks up, you talk, and you can ask "sorry, say that again?"

**UDP (User Datagram Protocol)** — A faster, no-guarantees protocol. It just fires packets off without setting up a call or checking they arrived. Used for video calls and games where speed beats perfection.
- *Analogy:* dropping postcards in a mailbox.

**Connection / connection semantics** — A *connection* is an ongoing communication channel between two programs. *Semantics* means "exact meaning and rules of behaviour": what happens when a connection opens, closes, breaks, or is reset.

**DNS (Domain Name System)** — The Internet's phone book. It converts a human name such as `api.example.com` into the IP address a computer needs.

**HTTP (HyperText Transfer Protocol)** — The language web browsers and servers use. A client sends a request such as "GET /products/42" and the server answers with data and a status number (200 = OK, 404 = not found).
- **HTTP/1.1, HTTP/2, HTTP/3** are successive versions. Newer ones are faster: HTTP/2 can interleave many requests on one connection, and HTTP/3 runs over a newer transport called QUIC that survives packet loss better.

**TLS (Transport Layer Security)** — The technology that encrypts (scrambles) traffic so eavesdroppers cannot read it. This is the "S" in HTTPS. Before encrypting, both sides do a *TLS handshake*: they agree on secret keys and the server proves its identity with a certificate.
- *Analogy:* two people agreeing on a secret code before talking in a crowded room.

**Infrastructure networking** — The networking of the machines and services that run applications (data centers, cloud networks), rather than of end-user devices.

**VPC (Virtual Private Cloud)** — A private, walled-off network that you carve out inside a cloud provider's (such as Amazon's AWS) data centers, so your servers can talk to each other privately.

**BGP (Border Gateway Protocol)** — The protocol big networks (ISPs, companies) use to tell each other "you can reach these IP addresses through me." It is how the whole Internet learns its routes.
- *Analogy:* airlines publishing which cities they fly to, so travel planners can build routes.

**Anycast** — A trick where many servers in different places share the *same* IP address, and the network automatically delivers each user to the nearest one. (Explained in depth in Section 5.)

**Service mesh** — A layer of helper software that manages how the many small services of a big application talk to each other (security, retries, monitoring) without changing the services' own code. A **sidecar proxy** is a small helper program that runs right next to each service and handles its network traffic. **mTLS (mutual TLS)** is TLS where *both* sides prove their identity, not just the server.
- *Analogy:* every employee gets a personal assistant (sidecar) who screens calls and checks ID badges.

**Rate limiting** — Capping how many requests a client may make in a period (e.g. 100 per minute) so nobody can overload the system.

**Backpressure** — A signal flowing backwards ("slow down, I'm full") from an overloaded part of a system to whatever is sending it work, so the sender slows instead of piling up work.
- *Analogy:* a full conveyor belt that makes the packing station pause instead of letting boxes fall on the floor.

</details>

- Chapter 3 (TCP/UDP, network layers, connection semantics)
- Chapter 4 (DNS, HTTP/1.1 vs HTTP/2 vs HTTP/3, TLS handshake)
- Chapter 5 (Infrastructure networking — VPCs, BGP, Anycast)
- Chapter 15 (Service Mesh — sidecar proxies, mTLS)
- Chapter 19 (Rate Limiting and Backpressure)

---

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A concrete skill you should have after reading. The numbered list is a checklist for yourself.

**Distinguish / implement / analyze / explain** — Verbs of increasing depth: tell apart, build in code, examine in detail, teach to someone else.

**OSI model, layer, L4, L7** — The OSI model is a famous way to describe networking as seven numbered layers. *Layer 4 (L4, the transport layer)* is about moving connections between computers (TCP/UDP, IP addresses, ports). *Layer 7 (L7, the application layer)* is about the meaning of requests (HTTP URLs, headers). So an "L4 load balancer" looks only at addresses and ports; an "L7 load balancer" reads the actual web request.
- *Analogy:* a mail sorter who reads only the address on the envelope (L4) versus one who opens the letter to read it (L7).

**Load balancing algorithm** — The rule a load balancer follows to pick which server gets each request (take turns, pick the least busy, and so on).

**Skewed traffic** — Traffic that is lopsided, e.g. a few users or a few requests are much heavier than the rest, so naive "fair" sharing becomes unfair.

**Backend** — A server (or group of servers) that sits behind a load balancer or gateway and does the real work. Clients never talk to it directly.

**Deployment / rolling deployment / zero-downtime** — *Deploying* means installing a new version of software on live servers. A *rolling* deployment replaces servers one (or a few) at a time so most keep serving users. *Zero-downtime* means users never notice any outage while this happens.
- *Analogy:* repainting a road lane by lane while traffic still flows, rather than closing the whole road.

**Connection draining** — Before taking a server out of service, stop sending it *new* requests and let the ones already in progress finish. Like a shop locking the door to new customers but letting those already inside finish paying.

**Health check semantics** — A *health check* is a small test the load balancer runs to see if a server is working. *Semantics* here means the exact rules: what counts as "healthy", how many failures before removal, and so on.

**Anycast routing, BGP, global load balancer** — Anycast and BGP were defined in the Prerequisites section above (many servers sharing one IP; the protocol that tells the Internet where IPs live). A *global load balancer* directs users to the nearest of several data-center regions around the world. **Cloudflare** is a company running a huge worldwide network that sits in front of websites; **AWS Global Accelerator** is Amazon's similar service. *Steering traffic geographically* = sending users to somewhere near them.

**Reverse proxy** — A server that receives requests on behalf of other servers and forwards them. (A "forward proxy" hides *clients*; a reverse proxy hides *servers*.) Nginx and HAProxy are popular reverse proxies.

**Service mesh ingress** — The specific entrance (*ingress* = way in) through which outside traffic enters a service mesh.

**Request routing** — Deciding which backend should handle a request, based on things like the URL path.
**Authentication offloading** — Having the gateway do the "who are you?" check once, so each backend does not need to.
**Circuit breaking** — Automatically stopping calls to a failing service for a while (like a household circuit breaker cutting power to prevent fire) so failures do not spread.

**TLS termination** — The point where encrypted TLS traffic is decrypted. Three strategies are named: *edge termination* (decrypt at the front door), *passthrough* (don't decrypt; pass the encrypted data straight on), and *re-encryption* (decrypt, inspect, then encrypt again for the next hop).

**Trade-off** — Choosing one benefit at the price of another (faster but less flexible, simpler but less safe). Engineering is mostly choosing sensible trade-offs.

**Netflix, Zuul2, adaptive concurrency limiter** — Netflix is the streaming company; *Zuul2* is the API gateway it built and open-sourced. *Concurrency* is how many requests are being handled at the same moment; a *limiter* caps it; *adaptive* means the cap adjusts itself automatically based on how the server is coping.

**Gradient-based throttling** — *Gradient* here is a ratio that measures "how much slower is it now than normal?"; *throttling* means deliberately slowing or rejecting some requests. Section 8 explains it step by step.

</details>

By the end of this chapter, you will be able to:

1. Distinguish L4 from L7 load balancing and explain when each is architecturally appropriate
2. Implement the five core load balancing algorithms and calculate their behavior under skewed traffic
3. Design a zero-downtime rolling deployment using connection draining and health check semantics
4. Explain how Anycast routing, BGP, and global load balancers (Cloudflare, AWS Global Accelerator) steer traffic geographically
5. Describe the architectural layering of reverse proxy, API gateway, and service mesh ingress and when each layer is necessary
6. Implement request routing, authentication offloading, and circuit breaking at the API gateway layer
7. Explain TLS termination strategies (edge termination, passthrough, re-encryption) and their security trade-offs
8. Analyze Netflix's Zuul2 adaptive concurrency limiter and implement gradient-based request throttling

---

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Edge layer** — The set of components (load balancers, gateways, reverse proxies, CDNs) that every incoming request meets first. *(Edge, load balancer, API gateway, reverse proxy: explained fully in "Chapter 31" title, "Prerequisites", and "Learning Objectives" above.)*

**CDN (Content Delivery Network)** — A worldwide set of servers that keep copies of popular files (images, web pages) close to users, so those files come from a nearby machine instead of from your faraway main server.
- *Analogy:* a chain of local warehouses so customers do not order from the single factory overseas.

**Origin** — Your own main server(s), the "source of truth" that a CDN or gateway fetches from when it does not already have the answer.

**Backend, pool, node, instance** — *Backend* was defined earlier. A *pool* is the group of identical backends sharing the work. A *node* (also *instance*) is one machine or running copy in that pool. "20 nodes" = 20 copies sharing the load.

**Health check** — A small automatic test ("are you OK?") the load balancer repeatedly sends to each backend; failures lead to removal from the pool. A *misconfigured* one, for example with too short a timeout, can wrongly judge healthy servers as dead.

**Drain the pool** — Remove servers from rotation. If healthy ones are wrongly removed, the few that remain get everything and may collapse.

**Cascade failure** — A chain reaction: one part fails, its work shifts to the others, they overload and fail too, and so on, like dominoes.
- *Example:* 20 servers share 20,000 requests/s (1,000 each). If 18 are wrongly removed, 2 servers must take 10,000 each and crash instantly.

**In-flight request** — A request that has been sent but not yet answered. If a server is shut down abruptly, in-flight requests are cut off and the user sees an error.

**Round-robin** — A load-balancing rule that takes turns: server 1, server 2, server 3, back to 1. It ignores whether a server is slow.

**GC pause (garbage collection)** — Many programming languages (Java, Go, etc.) automatically free memory the program no longer uses. This clean-up is called *garbage collection (GC)*. Sometimes the program must freeze briefly while GC runs; that freeze is a *GC pause*, usually milliseconds, occasionally hundreds of milliseconds.
- *Analogy:* a shop clerk who periodically stops serving to tidy the shelves.

**Queue** — A waiting line. Requests that arrive while a server is busy or frozen wait in a queue. "10,000 requests queued behind a stalled node" means 10,000 users are waiting for a frozen server while 19 others sit idle.

**Idle** — Doing nothing, available but unused.

**Latency, ms** — *Latency* is how long something takes from start to finish (e.g., from sending a request to getting the answer). *ms* = millisecond, a thousandth of a second. "200ms" is a fifth of a second.

**Region and Singapore edge** — A *region* is a geographic area where a cloud provider runs data centers (e.g. "US-East", "Sydney"). A *single-region* design has everything in one place; faraway users wait longer because signals take time to travel. An "edge in Singapore" is a nearby server that answers quickly instead.

**Malformed request / valid input** — A *malformed* request is broken or nonsensical (missing fields, wrong format, absurd size). *Valid input* is what a program expects. Programs that "assume all inputs are valid" can crash on bad data, so gateways filter it first.

**Microservice** — One small, focused program that does one job (user accounts, payments, product search); a large application is built from many of them that call each other. The alternative is one giant program ("monolith").

**Unprotected** — Without checks (authentication, limits, filters) in front of it.

**Anycast routing** — Many servers sharing one IP address; the network delivers each user to the nearest. *(Explained fully in "Prerequisites" above.)* The chapter calls its behaviour "physics" because speed-of-light travel time is the limiting factor.

**EWMA (Exponentially Weighted Moving Average)** — A way to keep a running average where recent measurements count more than old ones. A load balancer can use it to track each server's recent response time. Exact formula in Section 2.

**mTLS propagation** — *Propagation* means carrying something forward. "mTLS propagation from the edge into the service mesh" means keeping the verified, mutually-authenticated identity intact as a request moves deeper inside the system. *(mTLS and service mesh: explained in "Prerequisites" above.)*

**Fast, resilient, secure vs fragile, slow, vulnerable** — *Resilient* means able to keep working or recover when parts fail; *fragile* is the opposite; *vulnerable* means open to attack.

</details>

Every request from every user in the world enters your distributed system through the edge. The edge layer — load balancers, API gateways, reverse proxies, CDNs — is the first and most critical tier to get right. Mistakes here cascade everywhere:

- A misconfigured health check causes the load balancer to drain a healthy pool, routing all traffic to 2 surviving nodes instead of 20, causing a cascade failure
- A missing connection draining policy causes 30% of in-flight requests to fail during every deployment because the load balancer removes instances before they finish serving requests
- A naive round-robin algorithm routes equal traffic to a node that's experiencing GC pauses, queuing 10,000 requests behind a stalled node while 19 idle nodes wait
- A single-region load balancer means 200ms latency for Australian users when a Singapore edge would serve them in 20ms
- An unprotected API gateway means a single malformed request brings down a microservice that assumed all inputs were valid

This chapter covers the full edge architecture stack: from the physics of Anycast routing to the mathematics of EWMA-based adaptive load balancing, from the operational mechanics of connection draining to the security architecture of mTLS propagation from the edge into the service mesh. These are the systems that determine whether your application is fast, resilient, and secure — or fragile, slow, and vulnerable.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict its behaviour. This section gives you one picture of the edge.

**Untrusted vs trusted network** — The public Internet is *untrusted*: anyone, including attackers, can send you anything. Your private internal network is *trusted*: only your own machines are on it. The edge is the border between them.
- *Analogy:* the border control between two countries.

**Packet** — A small piece of data on the network. *(Explained in "Prerequisites" above.)*

**Authenticated** — The system has verified *who* is making the request (login, password, token). **Authorized** — the system has checked that this identified caller is *allowed* to do this specific thing. Being identified is not the same as being permitted.
- *Example:* showing your passport proves who you are (authentication); the visa decides whether you may enter (authorization).

**Rate-limited** — Capped on how many requests are allowed per time period. *(Defined in "Prerequisites" above.)*

**Routed** — Directed to the correct destination server.

**Minimum latency / maximum resilience** — As fast as possible and as tolerant of failures as possible.

**Load balancer / API gateway / CDN / origin** — Respectively: spreads work; enforces rules; serves cached copies from nearby; your real servers. *(Each explained fully in earlier sections above.)* The mental model's key claim is that each has a *distinct responsibility*.

**Conflating** — Mixing things together that should stay separate. If one component does everything, it becomes a *monolithic edge* (one giant block) that, if it breaks, breaks *monolithically* (everything fails at once).

</details>

***The edge is the boundary between the untrusted, uncontrolled internet and your controlled, trusted internal network. Every packet that crosses this boundary should be authenticated, authorized, rate-limited, and routed to the appropriate backend with minimum latency and maximum resilience. The load balancer distributes load; the API gateway enforces policy; the CDN absorbs cacheable requests before they reach your origin. Each layer has a distinct responsibility — conflating them produces a monolithic edge that fails monolithically.***

---

## Intuition: The Airport Analogy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy** — Explaining something unfamiliar by comparing it to something familiar. Here, the unfamiliar thing is edge architecture and the familiar thing is an airport.

**Passenger = request** — In the analogy each traveller stands for one request moving through the system.

**L4 load balancer (check-in counters)** — Routes using only simple facts such as which connection it came from; it does not open the contents. *(L4/L7 explained fully in "Learning Objectives" above.)* Like check-in staff who only look at your airline and ticket class.

**API gateway (security checkpoint)** — Verifies identity and enforces rules; rejects bad requests early. *(Explained fully in the title section above.)*

**L7 load balancer (gate assignment)** — Reads the request's content (such as the URL) to choose the destination, like a gate agent reading your boarding pass.

**Payload** — The actual content being carried (the "cargo"), as opposed to the addressing information on the outside. In a web request, the payload is the data and details inside.

**Inspecting a request** — Reading its contents (the URL, headers, body) in order to decide what to do.

**Global routing (Anycast)** — Automatically connecting each traveller to the nearest hub: the same address leads to a nearby server wherever you are. *(Anycast: see "Prerequisites" above.)* JFK, LAX and Heathrow are airports in New York, Los Angeles and London.

**Service mesh (internal terminal layout)** — The system managing how the services inside talk to each other. *(See "Prerequisites" above.)* The analogy's last line says the outside routing and the inside layout can be designed independently, each hiding its details from the other.

</details>

Think of an airport's passenger routing as a load balancing system:

- **Check-in counters (L4 load balancer):** Routes passengers to an open counter based on simple rules (airline, ticket class). Doesn't inspect the passenger's destination — just "open lane → send passenger there."
- **Security checkpoint (API gateway):** Verifies identity, checks for prohibited items, enforces rules. Rejects passengers who fail checks before they reach the gates.
- **Gate assignment (L7 load balancer):** Routes by destination (payload content). Flight to Tokyo → Terminal 3, Gate 22. This requires reading the boarding pass (inspecting the request).
- **Global routing (Anycast):** A traveler arriving at JFK vs LAX vs Heathrow automatically connects to the nearest hub — they don't manually choose which airport entry point to use.

The airline controls the internal terminal layout (service mesh). The airport controls the external routing (load balancer/API gateway). Neither needs to know the other's internal design.

---

## Visual Explanation: Full Edge Architecture Stack

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Stack / layer / tier** — A *stack* is things piled in order, each depending on the one below. A *layer* or *tier* is one level. Here a request passes down through four layers: global load balancer, regional L7 load balancer, API gateway, service mesh ingress, and finally the backend services.

**Diagram symbols** — Boxes are components; `│` and `▼` are the direction the request travels; `•` bullets list what each layer does; the text on the arrows (HTTPS, mTLS) says which protocol is used between layers.

**PoP (Point of Presence)** — A physical site (a data center rack in a city) where a provider such as Cloudflare keeps servers close to users. "Nearest PoP" = the closest such site.

**GeoDNS** — A DNS service that answers differently depending on where the asker is, e.g. giving European users a European server address. *(DNS explained in "Prerequisites" above.)*

**DDoS (Distributed Denial of Service) mitigation** — A DDoS attack uses huge numbers of hijacked computers to flood a site with fake requests so real users cannot get in. *Mitigation* means reducing or absorbing the damage, e.g. filtering fake traffic at the edge before it reaches you.

**TLS termination (L7)** — Decrypting encrypted traffic at this layer. *(TLS and termination: explained fully above.)* Doing it here means components behind it can read the HTTP request.

**HTTPS** — HTTP carried inside TLS encryption.

**Regionally terminated** — Decrypted in the regional data center rather than far away.

**Regional Layer 7 load balancer / reverse proxy** — An L7 load balancer (reads web requests) located inside one cloud region. Named products: **Nginx** (a very popular open-source web server and reverse proxy), **HAProxy** (an open-source load balancer known for speed), **AWS ALB (Application Load Balancer)** (Amazon's managed L7 load balancer), and **GCP GLB (Google Cloud Global/HTTP(S) Load Balancer)** (Google's equivalent). "Managed" means the cloud company runs it for you.

**SSL/TLS termination** — "SSL" is the older name of TLS; people still say both.

**HTTP/2 multiplexing** — Sending many requests and responses at the same time over a single connection, interleaved, instead of one after another.
- *Analogy:* one highway with many lanes rather than many single-lane roads.

**Health checking** — The periodic "are you OK?" test of each backend. *(Explained fully in "Learning Objectives"/"Why This Matters" above.)*

**Request routing by Host, path, header** — Choosing a backend by looking at the website name requested (the *Host*, e.g. `api.example.com`), the URL path (`/orders`), or extra labelled fields on the request (*headers*, e.g. `X-Version: beta`).

**Connection pooling** — Keeping a set of already-open connections ready to reuse, instead of opening a new one for each request (opening is slow). Like keeping taxis waiting at the stand rather than building a new taxi per passenger.

**Kong, AWS API Gateway, Apigee, Envoy** — Gateway products. *Kong* is a popular open-source API gateway. *AWS API Gateway* is Amazon's managed one. *Apigee* is Google's enterprise API management product. *Envoy* is a high-performance open-source proxy, originally from Lyft, often used as the building block of gateways and service meshes. "Custom Envoy/Nginx" means a team assembling its own gateway from these.

**Authentication (JWT / OAuth2 validation)** — Checking identity. A **JWT (JSON Web Token)** is a small signed digital pass that says "this user is Alice, valid until 3pm"; because it is signed, a server can verify it without calling anyone. **OAuth2** is a standard protocol for letting an app act for a user using such tokens. *Validation* = checking the signature and expiry.

**Authorization (RBAC, OPA policy)** — Checking permission. **RBAC (Role-Based Access Control)** gives permissions to roles ("admin", "viewer") and assigns users to roles. **OPA (Open Policy Agent)** is an open-source engine that evaluates written policy rules ("only admins may delete").

**Rate limiting (per-user, per-API-key, global)** — Limits counted separately for each user, for each *API key* (a secret string identifying an app that calls the API), or for everybody together.

**Request transformation** — Changing a request on the way through, e.g. adding or removing headers or rewriting the URL.

**Circuit breaking** — Stop calling a failing service. *(Explained in "Learning Objectives" above; full detail in Section 7.)*

**Request/response logging** — Recording a line for each request and response, for debugging and auditing.

**mTLS** — Mutual TLS. *(Prerequisites above.)* **Re-encryption** — decrypt, then encrypt again for the next hop.

**Istio IngressGateway / Linkerd** — *Istio* and *Linkerd* are two popular service-mesh products for Kubernetes (software that runs and manages containers). The *IngressGateway* is Istio's front door built on Envoy.

**Traffic shifting (canary)** — Gradually moving a small percentage of traffic to a new version to test it before everyone gets it. A *canary* is named after the canary birds used in coal mines to detect danger early.

**Observability (traces)** — Being able to see what a system is doing inside. A *trace* records the path of one request through all the services it touched, with timings.

**Pods, VMs, containers** — The units that actually run the backend programs. A *container* is a lightweight packaged program with everything it needs; a *pod* is Kubernetes' wrapper around one or more containers; a *VM (virtual machine)* is a software-simulated whole computer.

**Independently scalable** — Each layer can be enlarged (more copies added) without touching the others.

**Small teams vs large platforms** — The closing note: you do not always need all four layers. A small site can use one Nginx doing proxying and simple password checking; a big platform needs each layer separately.

</details>

```
                         Internet
                            │
                            ▼
              ┌─────────────────────────────┐
              │   Global Load Balancer /    │
              │   Anycast Edge (Cloudflare, │
              │   AWS Global Accelerator)   │
              │                             │
              │  • BGP Anycast: nearest PoP │
              │  • GeoDNS: regional routing │
              │  • DDoS mitigation at edge  │
              │  • TLS termination (L7)     │
              └──────────────┬──────────────┘
                             │ HTTPS (regionally terminated)
              ┌──────────────▼──────────────┐
              │      Regional Layer 7       │
              │    Load Balancer / Reverse  │
              │    Proxy (Nginx, HAProxy,   │
              │    AWS ALB, GCP GLB)        │
              │                             │
              │  • SSL/TLS termination      │
              │  • HTTP/2 multiplexing      │
              │  • Health checking          │
              │  • Request routing (Host,   │
              │    path, header matching)   │
              │  • Connection pooling       │
              └──────────────┬──────────────┘
                             │ HTTP/HTTPS (internal)
              ┌──────────────▼──────────────┐
              │        API Gateway          │
              │  (Kong, AWS API GW, Apigee, │
              │   custom Envoy/Nginx)       │
              │                             │
              │  • Authentication (JWT/     │
              │    OAuth2 validation)       │
              │  • Authorization (RBAC,     │
              │    OPA policy)              │
              │  • Rate limiting (per-user, │
              │    per-API-key, global)     │
              │  • Request transformation  │
              │  • Circuit breaking         │
              │  • Request/response logging │
              └──────────────┬──────────────┘
                             │ mTLS (internal services)
              ┌──────────────▼──────────────┐
              │      Service Mesh Ingress   │
              │   (Istio IngressGateway,    │
              │    Linkerd, Envoy proxy)    │
              │                             │
              │  • mTLS termination +       │
              │    re-encryption            │
              │  • Traffic shifting (canary)│
              │  • Observability (traces)   │
              └──────────────┬──────────────┘
                             │
              ┌──────────────▼──────────────┐
              │       Backend Services      │
              │  (Pods, VMs, containers)    │
              └─────────────────────────────┘

Not every system needs all four layers.
Small teams: Nginx reverse proxy + basic auth = sufficient.
Large platforms: All four layers, each independently scalable.
```

---

## Core Concepts

### 1. L4 vs L7 Load Balancing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Load balancer** — A traffic-director that spreads incoming requests across several identical servers. *(Explained fully in the chapter title section above.)*

**OSI model and layers** — A seven-layer way of describing networking, from cables (layer 1) up to applications (layer 7). A *layer* is one job in the stack. This section cares about two: layer 4 and layer 7. *(Introduced in "Learning Objectives" above.)*

**Transport layer (L4)** — The layer that moves data between two programs on different computers, using TCP or UDP. It knows IP addresses and ports but not what the data means.
**Application layer (L7)** — The layer where the data has meaning: web requests with URLs, headers, and bodies.

**TCP / UDP** — The two main transport protocols: TCP is reliable and connection-based (like a phone call), UDP is fast and fire-and-forget (like postcards). *(Explained fully in "Prerequisites" above.)*

**Source IP, destination IP, source port, destination port** — Every network connection is described by four numbers: *where it comes from* (the sender's IP address and port) and *where it is going* (the receiver's IP address and port). Example: `client_ip:54321 → 10.0.0.1:443`. Port 54321 is a temporary number the client's computer picks for this one conversation; 443 is the standard port for secure web traffic.
- *Analogy:* a letter with a return address (source) and a delivery address (destination).

**HTTP headers, URL path, request body** — An HTTP request has three kinds of information. The *URL path* is the part after the site name (`/api/products`). *Headers* are labelled extra details (`Authorization: Bearer xyz` carries a login token; `Accept: application/json` says "reply in JSON format"). The *body* is the main content you are sending (for example a form's data). A *header* is like the notes on the outside of a parcel; the *body* is what is inside.

**JSON** — A plain-text format for structured data, like `{"name":"Widget","price":19.99}`. Very common in web APIs.

**VIP (Virtual IP)** — An IP address that does not belong to one real machine but is the public "front number" of a whole group. Clients call the VIP; the load balancer quietly hands the call to a real server.
- *Analogy:* a company's main phone number that rings whichever receptionist is free.

**TCP SYN** — The very first packet of the TCP handshake ("SYN" is short for *synchronize*): the client's way of saying "I'd like to open a connection."

**NAT / DNAT (Network Address Translation / Destination NAT)** — A technique for rewriting addresses in packets as they pass through a device. *DNAT* rewrites the *destination*: packets addressed to the VIP are changed to be addressed to a chosen backend. *Rewrite* just means change.

**Data path** — The route the actual data takes. "Not in the data path after connection establishment" means that once the connection is set up, the load balancer stays out of the way (or only forwards raw packets).

**Sub-microsecond; µs; ms** — A *microsecond (µs)* is a millionth of a second; a *millisecond (ms)* is a thousandth. "Sub-microsecond per packet" means processing each packet in less than a millionth of a second — extremely fast because the balancer only glances at addresses.

**TLS termination / passthrough** — *Terminate* = decrypt the encrypted traffic here. *Passthrough* = do not decrypt; pass the scrambled bytes along untouched. An L4 balancer cannot read the content, so it can only pass encrypted data through. *(TLS explained in "Prerequisites" above.)*

**HAProxy (TCP mode), AWS NLB, Google Cloud TCP Proxy, IPVS, eBPF/Cilium** — Real L4 load balancers. *HAProxy* is a popular open-source balancer that can run in a plain-TCP mode or an HTTP-aware mode. *AWS NLB (Network Load Balancer)* is Amazon's managed L4 balancer. *Google Cloud TCP Proxy* is Google's. *IPVS* is a load-balancing feature built into the *Linux kernel* (the core of the Linux operating system, the software that manages the computer's hardware). *eBPF* is a Linux technology that lets small safe programs run inside the kernel for very fast packet handling, and *Cilium* is a project that uses it for networking and load balancing.

**Non-HTTP protocols: gRPC, raw TCP, WebSocket** — Not all traffic is web pages. *gRPC* is a fast protocol services use to call each other (it runs on top of HTTP/2). *Raw TCP* is custom data sent directly over TCP, with no HTTP. *WebSocket* is a long-lived two-way channel between browser and server, used for chat and live updates.

**Throughput** — How much work is done per unit time (requests per second, connections per second). *Maximum throughput* = the largest amount a system can handle.

**CPS and RPS** — *CPS* = connections per second (new connections opened each second); *RPS* = requests per second. One connection can carry many requests, so RPS can be much larger than CPS. "Millions CPS" is a huge number; "tens of thousands RPS per node" is more modest because L7 does more work per request. *Node* = one machine.

**PROXY protocol** — A small header some load balancers add at the start of a connection to tell the backend the *real* client IP address. Without it, the backend only sees the load balancer's address.

**Database connection load balancing; PgBouncer** — Spreading connections to a *database* (a program that stores and retrieves data) over several database servers. *PgBouncer* is a lightweight tool that sits in front of PostgreSQL (a popular database) and reuses a small number of connections for many clients.

**Terminate the HTTP connection / proxy** — An L7 balancer fully accepts the client's connection and reads the request, then opens a *separate* connection to the backend and *proxies* (passes along on behalf of) the request. Hence "two TCP connections": client-to-LB and LB-to-backend.
- *Analogy:* a translator who listens to you, then phones the other person and repeats your request.

**HTTP method (GET)** — The verb of a request. `GET` means "fetch"; others include POST (create), PUT (replace), DELETE.

**Host header / Host routing** — The `Host` header says which website was requested, so one balancer can serve `api.example.com` and `admin.example.com` to different pools. *Path routing* chooses by URL path. *Header routing* chooses by a header value. *Weight routing* sends fixed percentages (90% / 10%).

**Canary deployment** — Releasing a new version to a small slice of users first to catch problems early; named after canaries once used in coal mines as early warning.

**Bearer token** — A credential string sent in `Authorization: Bearer <token>`; whoever "bears" (holds) it is treated as allowed.

**SSL offload** — Letting the load balancer do the heavy encryption work so backends do not have to.

**HTTP/2 multiplexing** — Many requests sharing one connection at once. *(Explained fully in "Visual Explanation: Full Edge Architecture Stack" above.)*

**Nginx, Envoy Proxy, Traefik, Caddy, AWS ALB, GCP HTTP(S) LB** — L7 load balancers/reverse proxies. *Traefik* auto-discovers services in container platforms; *Caddy* is a web server known for automatic HTTPS. The others were introduced above.

**/healthz endpoint** — A special URL (`/healthz`) that a server answers with "I'm OK", used by health checks. An *endpoint* is one specific URL a program responds to.

**Memory per connection: bytes vs KB** — A *byte* holds one character; 1 KB (kilobyte) is about a thousand bytes. An L4 balancer remembers ~100 bytes per connection; an L7 balancer ~50 KB because it also tracks HTTP and TLS state. At a million connections that is 100 MB versus 50 GB, a big difference.

**DDoS protection (TCP flood vs HTTP-layer)** — *DDoS* = a flood of fake traffic meant to knock a site offline. A *TCP flood* overwhelms connection setup (L4). *HTTP-layer attacks* send plausible-looking web requests that waste server work (L7). Only an L7 device can see and filter the second kind.

**Metric / table notation** — A *metric* is a measured number. In the table, `<1ms` means "less than one millisecond", `~` means "approximately", `K` = thousand, `M` = million, and `2-5ms` is a range.

**Health check depth** — How thorough a health test is: an L4 balancer can only test "can I open a TCP connection?"; an L7 balancer can ask "does `GET /healthz` return success?"

</details>

The fundamental distinction is which layer of the OSI model the load balancer operates at.

#### L4 Load Balancing (Transport Layer)

L4 load balancers operate on TCP/UDP connections. They see source IP, destination IP, source port, destination port — but not the HTTP headers, URL paths, or request bodies.

```
L4 Load Balancer Operation:
  Client → TCP SYN to VIP (Virtual IP: 10.0.0.1:443)
  L4 LB: {src=client_ip:54321, dst=10.0.0.1:443}
  L4 LB selects backend (e.g., backend1:443) via NAT/DNAT
  Rewrites dst → {src=client_ip:54321, dst=backend1:443}
  TCP connection established directly between client and backend
  
  L4 LB is NOT in the data path after connection establishment:
  → Sub-microsecond per-packet processing
  → Cannot inspect HTTP headers or URL
  → Cannot route /api/products to one pool and /api/orders to another
  → Cannot terminate TLS (passes encrypted bytes through)
  
Examples: HAProxy (TCP mode), AWS NLB, Google Cloud TCP Proxy,
          IPVS (Linux kernel), eBPF-based LB (Cilium)

When to use L4:
  • Non-HTTP protocols (gRPC without HTTP/2 inspection, raw TCP, WebSocket)
  • Maximum throughput (millions of connections/second)
  • When the backend must see the real client IP (with PROXY protocol)
  • Database connection load balancing (PgBouncer frontend)
  • When TLS should be terminated at the backend, not the LB
```

#### L7 Load Balancing (Application Layer)

L7 load balancers terminate the HTTP connection, inspect the request, and make routing decisions based on application-layer content.

```
L7 Load Balancer Operation:
  Client → TLS handshake with LB → HTTP request received
  LB inspects: {method=GET, host=api.example.com, path=/api/products,
                headers={Authorization: Bearer xyz, Accept: application/json}}
  
  Routing decisions available:
  → Path routing: /api/products → products-service pool
                  /api/orders   → orders-service pool
  → Host routing: api.example.com → API pool
                  admin.example.com → admin pool
  → Header routing: X-Version: beta → canary pool
  → Weight routing: 90% → stable pool, 10% → canary pool
  
  L7 LB proxies the request to selected backend:
  Client ←→ L7 LB ←→ Backend
  (two TCP connections: client-to-LB, LB-to-backend)
  
  Cost: Two TLS handshakes, two TCP connections, per-request inspection
  Benefit: Rich routing, SSL offload, HTTP/2 multiplexing, 
           health checks at HTTP level, request logging

Examples: Nginx, HAProxy (HTTP mode), AWS ALB, GCP HTTP(S) LB,
          Envoy Proxy, Traefik, Caddy

When to use L7:
  • HTTP/HTTPS traffic (the vast majority of web APIs)
  • Path-based routing between microservices
  • TLS termination at the load balancer
  • Canary deployments (weight-based routing)
  • HTTP-level health checks (/healthz endpoint)
  • Request/response logging and observability
```

#### L4 vs L7 Performance Comparison

```
Metric               L4 NLB              L7 ALB
─────────────────────────────────────────────────────────────
Throughput           Millions CPS        Tens of thousands RPS/node
Latency added        <1ms                2-5ms (TLS + inspection)
Connections/second   1M+                 100K-500K
Memory per conn      ~100 bytes          ~50 KB (HTTP state)
DDoS protection      TCP flood only      HTTP-layer attacks too
TLS termination      No (passthrough)    Yes
Path-based routing   No                  Yes
Health check depth   TCP connect only    HTTP GET /healthz
CPS = connections per second; RPS = requests per second
```

---

### 2. Load Balancing Algorithms

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Algorithm** — A step-by-step recipe for solving a problem. A *load balancing algorithm* is the recipe a balancer follows to pick a server for each request.

**Backend pool** — The group of servers the balancer chooses from; written `[A, B, C, D]` (square brackets mean "a list of"). *(Explained in "Why This Matters" above.)*

**Round robin** — Take turns in order: A, B, C, D, then wrap around to A. Wrapping around means going back to the start after the last item.
- *Analogy:* dealing cards one at a time to each player.
- *Problem:* it ignores speed. If D is frozen by a *GC pause* (a short freeze while the language cleans up memory, defined in "Why This Matters"), every 4th request waits behind it. "Stateless backends" = servers that remember nothing between requests, so any server can answer any request.

**Uniform / heterogeneous** — *Uniform* = all the same. *Heterogeneous* = a mix of different kinds (some servers bigger than others).

**Weighted round robin** — Round robin but each server has a *weight*, a number saying how many turns it gets. Weights 4/3/2/1 (total 10) mean A gets 4 of every 10 requests (40%), B 30%, C 20%, D 10%. Pattern `A A A A B B B C C D` repeats.
- *Use:* a server with 4× the *CPU* (the chip that does the computing) should get more.
- *Problem:* *static* weights are fixed numbers you typed in; they do not notice when a server slows down.

**Active connection** — A connection that is open and in use right now.

**Least connections** — Send each new request to the server with the fewest active connections. If tied, use a *tie-break* (a secondary rule, here round-robin) to choose.
- *Why better:* handles *mixed workloads* (some requests take 1 ms, some 5 seconds) because a server stuck on slow requests accumulates connections and is automatically avoided.
- *Caveat:* the connection count is only a *proxy* (a stand-in measure) for real load.

**Database lock wait** — Databases make a request wait when another request is changing the same data (a *lock*). That can stall a server.

**EWMA (Exponentially Weighted Moving Average)** — A running average that gives newer measurements more weight and gradually forgets old ones. Imagine tracking a server's response time: each new reading nudges the average, and old readings fade away exponentially.
- *Example:* average is 100 ms, new reading is 500 ms. A smoothing factor of 0.1 gives 0.9×100 + 0.1×500 = 140 ms.
- Symbols: **α (alpha)** and **β (beta)** are Greek letters used as the names of the mixing factors. `e^(-age / half_life)` is the exponential-decay formula (`e` ≈ 2.718): the longer since the last update (*age*), the smaller β gets, so the new reading counts for more. A *half-life* of 30 s means an observation's influence halves every 30 seconds.

**Peak EWMA** — The score `ewma_latency × (active_requests + 1)`. Multiply a server's typical latency by how many requests it currently has (plus one for the new request): slow and busy servers get big scores; the balancer picks the *lowest* score. Used by *Finagle* (Twitter's networking library) and *Linkerd* (a service mesh). The "+1" ensures idle servers still have a non-zero score so latency still matters.

**Netflix Zuul2, Envoy** — Netflix's gateway and the open-source proxy; both can implement latency-aware balancing. *(Explained in "Learning Objectives" and "Visual Explanation" above.)*

**p99 / p99 ≈ 1000ms** — The *99th percentile* of latency: the time that 99% of requests beat, so only the slowest 1% are slower. It describes the "bad but not worst" experience. `≈` means "approximately equal to". If 25% of requests hit a 1000 ms server, p99 ≈ 1000 ms.

**Python code in this section** — Python is a popular beginner-friendly programming language. Meanings of the pieces used:
- `import math, time` — bring in ready-made toolkits (maths functions, clock functions).
- `from dataclasses import dataclass, field` and `@dataclass` — a shortcut that turns a plain description of fields into a full *class*.
- `class Backend:` — a class is a blueprint for creating objects that bundle data (fields such as `address`) and actions (*methods* such as `update_latency`).
- `address: str`, `float`, `int`, `list[Backend]` — *type hints*: notes on what kind of value each thing holds (text, decimal number, whole number, list of Backends). `-> float` after a method says what it returns.
- `= 100.0` after a field gives a *default value*; `field(default_factory=time.time)` means "when created, call the clock to fill this in".
- `ALPHA = 0.1` — a *constant*, a named fixed number.
- `def name(self, ...):` — defines a function/method; `self` means "this very object".
- `"""text"""` — a *docstring*, explanation text for humans.
- `time.time()` — the current time in seconds; `math.exp(x)` — e to the power x.
- `self.ewma_latency_ms = (...)` — assigning (storing) a value in a field.
- `min(self.backends, key=lambda b: b.score())` — pick the item with the smallest score; `lambda b: ...` is a tiny unnamed function.
- `try: ... finally: ...` — run the code in `try`; the `finally` part *always* runs, even on errors, so counters are always updated.
- `+= 1` / `-= 1` add/subtract one; `return` hands a value back.

**Sticky sessions / session affinity** — Always sending the same user to the same server. A *session* is the remembered state of one user's visit (e.g. their shopping cart). *Session store* = a shared place keeping that data so any server can read it; sticky routing avoids needing one.

**Hash / MD5 / hexdigest** — A *hash function* turns any input into a fixed-size scrambled number; the same input always yields the same output, but similar inputs give unrelated outputs. *MD5* is one such function; `.hexdigest()` shows the result in hexadecimal (base-16 digits 0-9, a-f), and `int(x, 16)` converts that to an ordinary number. `.encode()` turns text into bytes so the function can read it.

**Consistent hashing / ring / replicas / clockwise** — Picture a circle ("ring") of numbers. Each backend is placed on it at many points (*replicas*, also called virtual nodes, 150 per backend here, to spread them evenly). To route a request, hash its key to a point and walk *clockwise* to the first backend point. Same key → same backend. When a backend is added or removed only a small share of keys, about **O(K/N)** (*K* keys divided among *N* backends — "on the order of K/N"), move.
- *Analogy:* tables around a round dining room; each guest sits at the next free seat clockwise from their name's hash.

**bisect / insort / sorted_positions / `{}` / `idx`** — `bisect.insort` inserts a value into a sorted list keeping it sorted; `bisect.bisect` finds, very quickly, where a value would fit. `{}` creates a *dictionary* (a lookup table from keys to values). `idx` is short for *index* (position in a list). `if idx == len(...): idx = 0` wraps to the start. `for i in range(replicas)` repeats `replicas` times; `f"{backend}:replica:{i}"` is an *f-string* that fills values into text. `raise RuntimeError(...)` signals an error.

**Hot key / cold start / cache** — A *hot key* is one key getting a huge share of traffic. A *cache* is a quickly reachable store of recently used data; *cold start* means starting with an empty cache, which is slow until it fills.

**Hardware specs / CPU / GC** — Specs are the capabilities of a machine; the others were defined above.

**Trade-off phrase "state required"** — What each algorithm needs to remember: round robin needs a counter; least connections needs a count per server; EWMA a number per server; consistent hash a hash ring.

</details>

#### Algorithm 1: Round Robin

Distributes requests sequentially across backends:

```
Backend pool: [A, B, C, D]
Request 1 → A
Request 2 → B
Request 3 → C
Request 4 → D
Request 5 → A (wraps around)
...

Problem: All requests weighted equally regardless of response time.
         Backend D is experiencing a GC pause (500ms latency).
         Every 4th request gets queued for 500ms.
         19 other backends sit idle while D's queue grows.

Suitable for: Stateless backends with uniform request cost and
              similar backend hardware specs.
```

#### Algorithm 2: Weighted Round Robin

Assigns more requests to higher-capacity backends:

```
Backend pool: [A (weight=4), B (weight=3), C (weight=2), D (weight=1)]
Total weight: 10
Distribution: A gets 40%, B gets 30%, C gets 20%, D gets 10%

Pattern: A A A A B B B C C D A A A A B B B C C D ...

Use case: Heterogeneous hardware (some backends have 4x the CPU of others)
Problem: Static weights don't adapt to runtime slowness.
         If A becomes slow, it still gets 40% of traffic.
```

#### Algorithm 3: Least Connections

Routes to the backend with fewest active connections:

```
State: A=142 conn, B=89 conn, C=156 conn, D=91 conn
New request → sent to B (fewest: 89 connections)

Next request: A=142, B=90, C=156, D=91 → sent to B (90 < 91)
Next request: A=142, B=91, C=156, D=91 → tie: B or D (round-robin tie-break)

Better than round-robin for:
  - Mixed workloads (some requests take 1ms, others take 5s)
  - Backends that stall occasionally (GC, database lock wait)

Problem: Connection count is a proxy for load, not a direct measure.
         A backend with 100 fast connections may be less loaded than
         one with 10 slow connections.
```

#### Algorithm 4: Least Response Time (with EWMA)

Netflix's Zuul2 and Envoy both implement this: route to the backend with the lowest exponentially weighted moving average (EWMA) of response latency.

```python
import math
import time
from dataclasses import dataclass, field

@dataclass
class Backend:
    address: str
    ewma_latency_ms: float = 100.0  # Start with reasonable estimate
    active_requests: int = 0
    last_update: float = field(default_factory=time.time)
    
    # EWMA decay constant: higher alpha = more weight on recent observations
    ALPHA = 0.1  # α for exponential smoothing
    
    def update_latency(self, latency_ms: float):
        """Update EWMA after a request completes."""
        now = time.time()
        age = now - self.last_update
        
        # Decay factor: older observations matter less (time-based decay)
        # β = e^(-age / half_life_seconds)
        half_life = 30.0  # 30 second half-life
        beta = math.exp(-age / half_life)
        
        # Exponential moving average with time-based decay
        self.ewma_latency_ms = (
            beta * self.ewma_latency_ms +
            (1 - beta) * latency_ms
        )
        self.last_update = now
    
    def score(self) -> float:
        """
        Combined score: penalize both high latency AND high active request count.
        Lower score = better choice.
        
        This implements the "Peak EWMA" algorithm used by Finagle and Linkerd:
        score = ewma_latency × (active_requests + 1)
        
        The +1 prevents division/multiplication by zero and adds a base penalty
        for having any active requests (prefer idle backends).
        """
        return self.ewma_latency_ms * (self.active_requests + 1)


class EWMALoadBalancer:
    def __init__(self, backends: list[Backend]):
        self.backends = backends
    
    def select_backend(self) -> Backend:
        """Select backend with lowest Peak EWMA score."""
        return min(self.backends, key=lambda b: b.score())
    
    def send_request(self, request) -> any:
        backend = self.select_backend()
        backend.active_requests += 1
        
        start = time.time()
        try:
            response = backend.send(request)
            return response
        finally:
            latency_ms = (time.time() - start) * 1000
            backend.update_latency(latency_ms)
            backend.active_requests -= 1
```

**Why EWMA beats round-robin:**

```
Scenario: 4 backends. Backend D starts experiencing 1000ms latency
          (database lock contention). Other backends: 10ms.

Round Robin (every 4th request to D):
  25% of requests get 1000ms latency
  p99 ≈ 1000ms

EWMA (Peak EWMA):
  D's score: 1000ms × (active+1) → rapidly higher than others
  Load balancer routes <5% of requests to D
  p99 ≈ 15ms (slight elevation from D receiving occasional traffic)

After D recovers:
  D's EWMA decays back toward 10ms within ~30 seconds
  Load balancer automatically resumes normal distribution
  No manual intervention required
```

#### Algorithm 5: Consistent Hashing (Sticky Sessions)

Routes requests from the same client to the same backend (session stickiness without shared session store):

```python
import hashlib
import bisect

class ConsistentHashLB:
    """
    Route requests to backends based on a hash of the client key
    (e.g., session ID, user ID, request hash).
    Same key → same backend (until backend failure).
    Adding/removing backends only reshuffles O(K/N) keys.
    """
    
    def __init__(self, backends: list[str], replicas: int = 150):
        self.ring = {}
        self.sorted_positions = []
        
        for backend in backends:
            for i in range(replicas):
                key = f"{backend}:replica:{i}"
                position = int(hashlib.md5(key.encode()).hexdigest(), 16)
                self.ring[position] = backend
                bisect.insort(self.sorted_positions, position)
    
    def select(self, request_key: str) -> str:
        """Select backend for a given client/session key."""
        if not self.ring:
            raise RuntimeError("No backends available")
        
        # Hash the request key to a position on the ring
        pos = int(hashlib.md5(request_key.encode()).hexdigest(), 16)
        
        # Find first backend position >= request position (clockwise)
        idx = bisect.bisect(self.sorted_positions, pos)
        if idx == len(self.sorted_positions):
            idx = 0  # Wrap around
        
        return self.ring[self.sorted_positions[idx]]

# Usage: session-sticky routing
lb = ConsistentHashLB(["backend1:8080", "backend2:8080", "backend3:8080"])
session_id = "user-session-abc123"
backend = lb.select(session_id)  # Always routes to same backend for same session
```

**When to use consistent hashing:** Stateful backends that cache session data locally (in-memory), connection pooling optimization (same DB connections reused), or when the cost of switching backends is high (cache cold-start).

---

### 3. Health Checking: Active vs Passive

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Health checking (active vs passive)** — The load balancer's method of deciding which backends may receive traffic. *Active* = it sends test requests itself on a timer. *Passive* = it watches how real requests fare. *(Health check basics: "Why This Matters" above.)*

**Synthetic request** — A made-up request created just to test something, not from a real user.

**Nginx upstream block** — In Nginx, an *upstream* is a named group of backend servers. `server backend1:8080;` lists one backend (`backend1` is its name and `8080` its port). `#` starts a comment (note to humans).

**Nginx directives `check interval=3000 rise=2 fall=3 timeout=1000 type=http`** — Settings of an add-on active health-check module (it is only in paid *Nginx Plus* or via a third-party module for the free "OSS" version): `interval=3000` means test every 3000 ms (3 s); `fall=3` means 3 failures in a row mark a server *unhealthy*; `rise=2` means 2 successes in a row mark it *healthy* again; `timeout=1000` means a check fails if no answer in 1 s; `type=http` means do an HTTP test. `check_http_send "GET /healthz HTTP/1.0\r\n\r\n"` is the exact text sent (`\r\n` is a line break; two in a row end the request); `check_http_expect_alive http_2xx http_3xx` says answers with status codes in the 200s or 300s mean "alive".

**HTTP status code classes** — 2xx = success, 3xx = redirect, 4xx = client's mistake (404 not found), 5xx = server's mistake (500 error, 502 bad gateway, 503 unavailable).

**State machine** — A diagram of states and the events that move between them. Here: HEALTHY →(3 failures)→ UNHEALTHY →(2 successes)→ HEALTHY.

**Consecutive** — In a row without interruption. Requiring consecutive failures protects against *flapping*: rapidly switching between healthy and unhealthy because of brief hiccups (like a flickering light switch).

**Liveness vs readiness** — *Liveness*: "is the program alive (not frozen)?" If not, restart it. *Readiness*: "is it ready to take traffic right now?" If not, just stop sending traffic without restarting (useful while starting up or shutting down). Different questions, so use different URLs: `/healthz` and `/readyz`.

**Kubernetes** — A system that runs and manages containers across many machines: starts them, restarts failures, and routes traffic. A **container** is a packaged program and a **pod** is Kubernetes' unit that wraps containers. *(See "Visual Explanation" above.)*

**Dependency (database, Redis)** — Something your program needs in order to work. A *database* stores data permanently; **Redis** is a very fast in-memory data store often used as a cache. Why avoid checking them in liveness: a database outage is not fixed by restarting your program, and restarting everything makes it worse.

**Go code (the language)** — Go is a language from Google, popular for network servers. Meanings:
- `package`, `import` — which file group this belongs to and which libraries it uses.
- `func name(w http.ResponseWriter, r *http.Request)` — a function that handles one web request: `r` is the incoming request, `w` is where the reply is written (`*` means a *pointer*, a reference to the original).
- `w.WriteHeader(http.StatusOK)` — set the status (200); `http.StatusServiceUnavailable` is 503.
- `w.Write([]byte(...))` — write the response text as bytes; backticks `` `...` `` make a raw text string.
- `context.WithTimeout(r.Context(), 500*time.Millisecond)` — create a *context*, a handle that says "give up after 500 ms"; `defer cancel()` schedules cleanup for when the function ends.
- `checks := []struct { name string; fn func(context.Context) error }{ ... }` — a list of little records, each with a name and a check function that may return an `error`.
- `for _, check := range checks` — loop through the list, ignoring the position number `_`.
- `if err := check.fn(ctx); err != nil` — run the check; `nil` means "no error", so non-nil means failed.
- `json.NewEncoder(w).Encode(map[string]string{...})` — write a lookup table of text pairs as JSON.
- `return` ends the function early; `:=` creates and sets a variable.

**Passive health checking / outlier detection** — Watching real traffic and *ejecting* (temporarily removing) a server that is a statistical *outlier*, worse than its peers.

**YAML** — A human-readable configuration format using indentation: `key: value`, nested by spaces.

**Envoy settings** — `cluster` = a group of backends; `consecutive_5xx: 5` = eject after 5 server-error answers in a row; `interval: 10s` = how often to evaluate (10 seconds); `base_ejection_time: 30s` = first ejection lasts 30 s; `max_ejection_percent: 50` = never remove more than half the pool (so you never empty it); `success_rate_minimum_hosts: 5` and `success_rate_request_volume: 100` = need enough servers and requests for a fair comparison; `success_rate_stdev_factor: 1900` = eject a server whose success rate is more than 1.9 *standard deviations* below the average (a standard deviation measures typical spread; 1900 means 1.9 because Envoy divides by 1000).

**Exponential backoff** — Each repeated ejection lasts longer (30 s, 60 s, 120 s … up to a cap), like waiting longer each time before retrying.

**False positive** — A wrongly raised alarm: a healthy server judged unhealthy. A synthetic check can mislead because the check is not like real traffic.

**Timeout, depth, memory pressure, partial DB lock** — *Timeout* = max wait. *Depth* = how thoroughly something is tested. *Memory pressure* = the server nearly out of memory, making it slow. A *partial lock* = some operations blocked while others work: such servers can pass a simple `/healthz` yet fail real requests.

**Table terms** — "Interval-bounded" = detection can take up to one check interval; "no overhead" = passive checking adds no extra traffic.

</details>

Health checking is how load balancers determine which backends can receive traffic.

#### Active Health Checking

The load balancer periodically sends synthetic requests to each backend:

```yaml
# Nginx upstream health check configuration
upstream products_backend {
    server backend1:8080;
    server backend2:8080;
    server backend3:8080;
    
    # Active health check (Nginx Plus / OSS with nginx_upstream_check_module)
    check interval=3000 rise=2 fall=3 timeout=1000 type=http;
    check_http_send "GET /healthz HTTP/1.0\r\n\r\n";
    check_http_expect_alive http_2xx http_3xx;
}
```

```
Health check state machine:
  HEALTHY → fail_count >= fall (3) → UNHEALTHY
  UNHEALTHY → success_count >= rise (2) → HEALTHY
  
  Interval: 3 seconds between checks
  Timeout: 1 second (check fails if no response within 1s)
  
  Fall=3: Backend must fail 3 consecutive checks before removal
          (prevents flapping on transient failures)
  Rise=2: Backend must pass 2 consecutive checks before readmission
          (prevents premature readmission during unstable recovery)
```

**Health check endpoint design:**

```go
// /healthz endpoint: liveness (is the process alive?)
// /readyz endpoint: readiness (is this instance ready to serve traffic?)

// These are DIFFERENT and both needed:
// Liveness: if fails, Kubernetes restarts the container
// Readiness: if fails, Kubernetes AND load balancer remove from traffic pool
//            without restarting (useful during startup, graceful shutdown, etc.)

func livenessHandler(w http.ResponseWriter, r *http.Request) {
    // Minimal: is the process running and not deadlocked?
    // DO NOT check external dependencies here (DB, Redis)
    // A DB outage should NOT restart all pods — it should just stop sending traffic
    w.WriteHeader(http.StatusOK)
    w.Write([]byte(`{"status":"alive"}`))
}

func readinessHandler(w http.ResponseWriter, r *http.Request) {
    // Check all dependencies needed to serve requests
    ctx, cancel := context.WithTimeout(r.Context(), 500*time.Millisecond)
    defer cancel()
    
    checks := []struct {
        name string
        fn   func(context.Context) error
    }{
        {"database", checkDBConnection},
        {"redis", checkRedisConnection},
        {"config", checkConfigLoaded},
    }
    
    for _, check := range checks {
        if err := check.fn(ctx); err != nil {
            w.WriteHeader(http.StatusServiceUnavailable)
            json.NewEncoder(w).Encode(map[string]string{
                "status": "not_ready",
                "failed": check.name,
                "error":  err.Error(),
            })
            return
        }
    }
    
    w.WriteHeader(http.StatusOK)
    json.NewEncoder(w).Encode(map[string]string{"status": "ready"})
}
```

#### Passive Health Checking (Outlier Detection)

Instead of sending synthetic requests, passive health checking monitors real request outcomes:

```yaml
# Envoy outlier detection configuration
cluster:
  name: products_backend
  outlier_detection:
    consecutive_5xx: 5          # Remove after 5 consecutive 5xx responses
    interval: 10s               # Evaluation interval
    base_ejection_time: 30s     # First ejection: 30 seconds
    max_ejection_percent: 50    # Never eject more than 50% of the pool
    
    # Latency-based ejection:
    success_rate_minimum_hosts: 5      # Need at least 5 hosts for comparison
    success_rate_request_volume: 100   # Need at least 100 requests per host
    success_rate_stdev_factor: 1900    # Eject if success rate > 1.9 stdev below mean
    
    # After ejection, the host undergoes exponential backoff before readmission:
    # 1st ejection: 30s, 2nd ejection: 60s, 3rd: 120s, ... max: 300s
```

**Passive vs active trade-off:**

| Dimension | Active | Passive |
|---|---|---|
| Detection speed | Interval-bounded (3s default) | Immediate (next real request) |
| False positives | Possible (synthetic ≠ real traffic) | Low (based on real traffic) |
| Traffic to backends | Additional (health check load) | Zero overhead |
| Works without traffic | Yes | No (needs real requests to detect) |
| Depth | /healthz only | Full request/response semantics |

**Production pattern:** Use both. Active health checking prevents any traffic to truly dead backends. Passive outlier detection catches subtly unhealthy backends that pass /healthz but fail real requests (partial DB lock, slow CPU, memory pressure causing slow responses).

---

### 4. Connection Draining: Zero-Downtime Deployments

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Connection draining / graceful shutdown / deregistration delay** — Three names for one idea: before a server leaves the pool, stop giving it new work and give existing requests time to finish. *Deregistration* = removing from the load balancer's list. *(Overview: "Learning Objectives" above.)*
- *Analogy:* a restaurant closing: lock the door, let seated diners finish, then switch off the lights.

**In-flight request** — A request sent but not yet answered. *(See "Why This Matters" above.)*

**Process, signal, SIGTERM, SIGKILL, SIGINT** — A *process* is a running program. A *signal* is a short message the operating system sends to a process. **SIGTERM** means "please shut down" (the program may clean up first). **SIGKILL** means "stop immediately" (cannot be caught). **SIGINT** is what Ctrl+C sends.

**TCP RST (reset)** — A packet that abruptly kills a connection. Clients see errors such as `ERR_CONNECTION_RESET` or **502 Bad Gateway** (a proxy's way of saying "the server behind me returned garbage or vanished").

**Rolling deployment arithmetic** — If 10 pods are restarted one at a time and each drops 230 requests, 10 × 230 = 2,300 errors per release.

**Kubernetes termination sequence** — When Kubernetes stops a pod it (1) removes it from the list of endpoints, (2) runs the *preStop hook*, (3) sends SIGTERM, (4) waits `terminationGracePeriodSeconds` (default 30 s), then (5) sends SIGKILL. In reality steps run partly in parallel, which is why endpoint removal may still be propagating when SIGTERM arrives. *(Kubernetes: defined in "Health Checking" above.)*

**Service discovery; Consul; Kubernetes Endpoints** — *Service discovery* = a live directory of which servers are available. *Consul* is a product that provides one; *Endpoints* is Kubernetes' built-in list of pod addresses behind a service.

**Listen socket** — The "open door" a server uses to accept new connections. Closing it stops new connections but leaves existing ones running. `readiness=false` = telling the system "I'm not ready", so it stops sending traffic.

**Cloud load balancer settings** — `deregistration_delay = 300s` (AWS ALB), `drain_timeout_sec = 300s` (Google Cloud), and `drain_time_s = 600s` (Envoy) are the maximum times each will wait for in-flight requests to finish.

**YAML config terms** — *(YAML: explained in "Health Checking" above.)* `spec`, `template`, `containers`, `name` describe nested parts of a Kubernetes *Deployment* (the object that says "run N copies of this container"). `terminationGracePeriodSeconds: 60` = the overall shutdown budget. `lifecycle.preStop.exec.command` = a command run just before termination. `/bin/sh -c "sleep 5"` starts a shell (`/bin/sh`) and tells it (`-c`) to run `sleep 5`, i.e. wait 5 seconds. The wait gives the rest of the system time to notice the pod is leaving (*propagation delay*).

**Time budget** — The remaining time: 60 s total − 5 s preStop = 55 s for in-flight work.

**Go graceful-shutdown code** — Extra meanings beyond the Health Checking section:
- `mux := http.NewServeMux()` / `mux.HandleFunc("/path", handler)` — a *mux* (multiplexer, a request router) mapping URL paths to handler functions.
- `&http.Server{Addr: ":8080", Handler: mux}` — create a server listening on port 8080.
- `go func() { ... }()` — start a *goroutine*: a lightweight task running at the same time as the rest of the program, so the server runs in the background.
- `server.ListenAndServe()` — begin serving; it returns `http.ErrServerClosed` after a normal shutdown, which is not a real error.
- `log.Println`, `log.Printf`, `log.Fatalf` — write log lines (the last also exits).
- `quit := make(chan os.Signal, 1)` — a *channel*, a pipe goroutines use to pass values; here it carries signals. `signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)` says "put these signals into the channel". `sig := <-quit` *blocks* (waits) until one arrives.
- `ctx, cancel := context.WithTimeout(context.Background(), 50*time.Second)` — a 50-second deadline; `server.Shutdown(ctx)` stops accepting new connections and waits for in-flight ones, or until the deadline. `%v` prints a value in a log line.

**Time notation `T+0:05`** — "T plus 0 minutes 5 seconds": time elapsed since the event started.

</details>

Connection draining (also called "graceful shutdown" or "deregistration delay") is the mechanism that allows in-flight requests to complete before a backend is removed from the load balancer pool.

#### The Problem Without Connection Draining

```
Deployment without connection draining:
  T+0:00  Deployment starts. 20 backends, each handling ~5000 req/s.
  T+0:01  Kubernetes sends SIGTERM to backend1's container.
  T+0:01  Load balancer has 230 in-flight requests to backend1.
  T+0:02  Container exits immediately on SIGTERM.
  T+0:02  230 in-flight requests receive TCP RST (connection reset).
  T+0:02  Clients see: ERR_CONNECTION_RESET / 502 Bad Gateway.
  
  With 10-minute rolling deployment (1 pod at a time):
  10 pod restarts × 230 reset connections = 2,300 errors per deployment
  User-visible error rate spike during every deploy.
```

#### Connection Draining Implementation

```
Connection draining with SIGTERM → Graceful shutdown:

  T+0:00  Kubernetes sends SIGTERM to pod
  T+0:00  Load balancer receives deregistration signal
           (Kubernetes → cloud LB API: "remove backend1 from pool")
          
  T+0:00  Pod: receives SIGTERM → starts graceful shutdown sequence:
    1. Remove itself from service discovery (Consul, Kubernetes Endpoints)
    2. Stop accepting NEW connections (close listen socket or set readiness=false)
    3. Allow existing connections to complete
    4. Wait up to terminationGracePeriodSeconds (default: 30s)
    5. Exit cleanly (or SIGKILL after grace period)
    
  T+0:05  Last in-flight request completes on backend1.
  T+0:05  backend1 exits cleanly.
  T+0:05  Zero in-flight requests disrupted. Zero client errors.
  
  AWS ALB: "deregistration_delay" = 300s (wait up to 300s for in-flight to drain)
  GCP LB: "drain_timeout_sec" = 300s
  Envoy: "drain_time_s" = 600s
```

**Kubernetes preStop hook for graceful shutdown:**

```yaml
# kubernetes/deployment.yaml
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 60  # Must be > preStop sleep + app drain time
      containers:
        - name: api-server
          lifecycle:
            preStop:
              exec:
                command:
                  - /bin/sh
                  - -c
                  # Sleep 5s: allows Kubernetes Endpoints controller to propagate
                  # the pod removal to all load balancers and Envoy sidecars.
                  # Without this sleep, new requests may still be routed to the
                  # pod for ~5s after SIGTERM because of controller propagation delay.
                  - "sleep 5"
          
          # The app must handle SIGTERM gracefully:
          # 1. Stop accepting new connections
          # 2. Finish in-flight requests
          # 3. Exit
          # Time budget: terminationGracePeriodSeconds - preStop duration
          #            = 60s - 5s = 55s for in-flight requests to complete
```

**Go graceful shutdown:**

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/api/products", productsHandler)
    mux.HandleFunc("/readyz", readinessHandler)
    mux.HandleFunc("/healthz", livenessHandler)
    
    server := &http.Server{
        Addr:    ":8080",
        Handler: mux,
    }
    
    // Start server in background goroutine
    go func() {
        log.Println("Server listening on :8080")
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("ListenAndServe: %v", err)
        }
    }()
    
    // Wait for shutdown signal
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
    sig := <-quit
    
    log.Printf("Received signal %v — initiating graceful shutdown", sig)
    
    // Create context with timeout for graceful shutdown
    // Must complete within terminationGracePeriodSeconds - preStop sleep
    ctx, cancel := context.WithTimeout(context.Background(), 50*time.Second)
    defer cancel()
    
    // Shutdown: stop accepting new connections, wait for in-flight to complete
    if err := server.Shutdown(ctx); err != nil {
        log.Printf("Server shutdown error (forced): %v", err)
    }
    
    log.Println("Server shut down cleanly")
}
```

---

### 5. Global Load Balancing and Anycast Routing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Global load balancing** — Spreading users over data centers in *different parts of the world*, usually sending each user to the nearest, instead of only spreading them over servers in one building. *(Basic load balancing: explained in the title section above.)*

**Region / origin / PoP** — A *region* is a geographic area with cloud data centers (e.g. "AWS us-east-1", in the US state of Virginia). The *origin* is your real server. A *PoP (Point of Presence)* is a smaller site run by a provider such as Cloudflare in many cities, closer to users. *(Explained in earlier sections above.)*

**Latency** — Delay. Here it is dominated by physics: signals cannot go faster than light.

**Speed of light in fibre** — Internet cables are glass fibres carrying light. Light in glass travels at about two thirds of its vacuum speed ("2/3 of c", where *c* is the speed of light, 300,000 km/s), so roughly 200,000 km/s. Hence 16,000 km takes about 16,000 ÷ 200,000 = 0.08 s = 80 ms one way.
- *Notation:* `km` = kilometre; `ms` = millisecond.

**One-way transit vs round trip (RTT)** — *One-way* is the trip to the server; a *round trip* is there-and-back, so double. *RTT (Round-Trip Time)* is how long a message plus its reply takes. 80 ms one way → 160 ms RTT, the *minimum* (real networks add delays).

**Handshake cost** — Before sending any data, TCP needs one RTT to open the connection and TLS (encryption set-up) needs another. So "with TCP handshake + TLS: 160 ms × 2 = 320 ms before first byte" means two round trips of waiting before the real request even leaves. Shorter RTT to a nearby PoP shrinks both. "24x faster" = 320 ÷ 13 ≈ 24. *(TCP and TLS: see "Prerequisites" above.)*

**First byte** — The moment the first piece of the answer arrives; a common way to judge how snappy a site feels.

**Anycast** — Many machines in different places announce the *same IP address*; the Internet's routers deliver each user's packets to the closest one. The opposite of *unicast* (one address = one machine).
- *Analogy:* the emergency number 911/112: dial the same digits anywhere and you reach the nearest call centre.

**BGP (Border Gateway Protocol), AS, ISP, routing table** — The Internet is made of thousands of independent networks, each called an *Autonomous System (AS)* with a number (Cloudflare's is `AS13335`). An *ISP (Internet Service Provider)* is the company that connects you. They use BGP to announce which IP ranges they can reach. Each router keeps a *routing table*, a list of "to reach this range, go via that neighbour", and picks the best entry. "Announcing" a range = advertising "send traffic for these IPs to me". If a PoP fails and stops announcing, others take over within seconds.

**CIDR notation `104.16.0.0/12`** — A compact way to write a *range* of IP addresses. The number after `/` says how many leading bits are fixed; `/12` is a block of about a million addresses starting at 104.16.0.0. (Here described as "an example".)

**Peering, DE-CIX, LINX, Equinix** — *Peering* means two networks connecting directly to swap traffic. *DE-CIX* (Frankfurt), *LINX* (London), and *Equinix* exchanges are large buildings where many networks plug in together (*Internet exchange points*). City names like Frankfurt, Singapore and Sydney simply identify PoP locations.

**Hops and "distance"** — A *hop* is one router the packet passes through. The text uses "distance in hops" as a simplified way to say "the nearer announcement wins". *Note:* in reality BGP prefers routes by policy and the number of networks (AS path) crossed, not strictly physical distance, so "nearest" means network-topologically nearest, which is usually but not always geographically nearest.

**DNS A record, resolver, TTL, DNS propagation** — An *A record* is a DNS entry mapping a name to an IPv4 address. A *resolver* is the DNS server your device asks (often your ISP's). *TTL (Time To Live)* is how long an answer may be remembered before asking again. *Propagation delay* is the wait before a changed DNS answer reaches everyone, because of those caches. Static IPs avoid this wait.

**GeoDNS vs Anycast** — GeoDNS picks the answer based on *where the resolver is* (which may be far from the actual user, e.g. a public DNS service), and it is slowed by TTL caching. Anycast picks by network path and reroutes automatically within seconds if a site fails.

**AWS Global Accelerator** — An Amazon service giving you two fixed Anycast IPs; users enter Amazon's network at the nearest edge and then travel over Amazon's own private *backbone* (high-capacity private cables) to your servers. It works for any TCP/UDP traffic, not just HTTP. *Jitter* means variation in delay; a private backbone has less of it than the public Internet.

**Cloudflare (reverse proxy mode)** — A company with 300+ city PoPs. In *reverse proxy mode*, users connect to Cloudflare, which forwards to your origin. It also provides:
- **CDN caching** — keeping copies of responses at the edge. *Cache hit* = answer found locally (no origin trip); *cache miss* = must fetch from origin. *(CDN: "Why This Matters" above.)*
- **WAF (Web Application Firewall)** — filters out requests that look like attacks (e.g. SQL injection).
- **DDoS mitigation** and **Bot Management** — absorbing floods and blocking automated abusers.
- **HTTP/3 (QUIC)** — the newest HTTP version, built on UDP-based QUIC. *(HTTP versions: "Prerequisites" above.)*
- **Argo Smart Routing** — Cloudflare's paid feature that sends traffic along the fastest of several backbone paths to your origin.

**Failover** — Automatically switching to a backup when something fails.

**Workload, IoT, gaming** — A *workload* is a type of work a system does. *IoT (Internet of Things)* means everyday devices (thermostats, sensors) connected to the Internet. These often use non-web protocols, which is why TCP/UDP acceleration matters.

</details>

For globally distributed applications, routing users to the nearest regional endpoint is critical for latency. A user in Sydney connecting to a US-East origin experiences:

```
Sydney → US-East (AWS us-east-1):
  Physical distance: ~16,000 km
  Speed of light in fiber: ~200,000 km/s (2/3 of c)
  One-way transit: 16,000 / 200,000 = 80ms
  Round-trip: 160ms minimum
  With TCP handshake + TLS: 160ms × 2 = 320ms before first byte
  
Sydney → Sydney/Singapore (nearest PoP):
  Distance: ~650 km to Singapore
  One-way: 650 / 200,000 = 3.25ms
  Round-trip: 6.5ms minimum
  With TCP + TLS: 13ms before first byte
  
Latency improvement: 320ms → 13ms = 24x faster for Sydney users
```

#### Anycast Routing

Anycast is a routing technique where multiple servers worldwide share the same IP address. BGP routing protocol ensures each client connects to the nearest (topologically) instance of that IP.

```
Anycast IP: 104.16.0.0/12 (Cloudflare's range — example)

Cloudflare announces 104.16.0.0/12 from:
  - Frankfurt PoP (AS13335, via DE-CIX peering)
  - London PoP (AS13335, via LINX peering)
  - New York PoP (AS13335, via Equinix-NY peering)
  - Singapore PoP (AS13335, via Equinix-SG peering)
  - Sydney PoP (AS13335, via Equinix-SY peering)
  - ... 300+ cities

Client in Frankfurt:
  DNS: api.example.com → 104.16.0.1 (Cloudflare Anycast IP)
  BGP routing table at Frankfurt ISP: 
    104.16.0.0/12 via AS13335 (Frankfurt PoP) — distance 0 hops
    104.16.0.0/12 via AS13335 (London PoP) — distance 3 hops
  → Traffic routes to Frankfurt PoP automatically

Client in Sydney:
  Same DNS response: api.example.com → 104.16.0.1
  Sydney ISP BGP routing table:
    104.16.0.0/12 via AS13335 (Sydney PoP) — distance 1 hop
    104.16.0.0/12 via AS13335 (Singapore PoP) — distance 4 hops
  → Traffic routes to Sydney PoP automatically

No DNS change needed for geographic routing.
BGP handles it automatically, sub-second rerouting on PoP failure.
```

#### AWS Global Accelerator vs Cloudflare

```
AWS Global Accelerator:
  Two static Anycast IPs (stable, no DNS propagation delay)
  AWS backbone routing (not public internet between PoP and origin)
  PoPs in 30+ countries
  Accelerates TCP/UDP (not just HTTP)
  Good for: Any TCP workload, gaming, IoT, mixed protocols
  
  Architecture:
  Client → Nearest AWS Edge PoP → AWS backbone → Regional origin
  Public internet: client → edge only (typically <50ms)
  AWS backbone: edge → origin (dedicated, low-jitter)

Cloudflare (reverse proxy mode):
  True Anycast across 300+ cities (largest PoP footprint)
  CDN caching at the edge (cacheable responses never hit origin)
  WAF, DDoS mitigation, Bot Management at edge
  HTTP/3 (QUIC) support to clients
  
  Architecture:
  Client → Cloudflare edge (one hop, nearest city)
           → Cache hit: respond from edge (0 origin requests)
           → Cache miss: Cloudflare → origin (Argo Smart Routing optimizes path)

GeoDNS vs Anycast:
  GeoDNS: DNS server returns different A record based on client's resolver IP
    Problem: DNS TTL means stale routing for minutes; resolver IP ≠ client IP (CDN proxies)
  Anycast: Same IP globally, BGP routing selects nearest node
    Better: Sub-second failover, exact routing based on network topology
    Use case: Latency-critical, high-availability global services
```

---

### 6. TLS Termination Strategies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**TLS (Transport Layer Security)** — Encryption for network traffic, so only the two ends can read it. *(Explained fully in "Prerequisites" above.)*

**Encryption, plaintext, key** — *Encrypting* scrambles data using a secret number called a *key*; only someone with the right key can unscramble it. *Plaintext* is readable, unscrambled data. "Unencrypted traffic between LB and backend" means anyone who can listen on that internal cable could read it.

**Certificate and certificate authority** — A *certificate* is a digital ID card that proves a server really owns a domain name (e.g. `api.example.com`). It is signed by a trusted *certificate authority (CA)*. *Let's Encrypt* is a free CA that issues certificates automatically. *Certbot* and *cert-manager* are tools that request and renew them automatically (certificates expire every few months).

**TLS termination** — Where encrypted traffic gets decrypted. Four strategies:
1. **Edge termination** — decrypt at the load balancer/CDN; plain HTTP after that. Simple and lets you inspect traffic; but the internal hop is unprotected.
2. **Passthrough** — the balancer does not decrypt; it forwards encrypted bytes. It can only read **SNI (Server Name Indication)**, the website name a client announces in clear text at the start of a TLS connection, so it can still choose a destination. Backends keep their own certificates. Used where regulations (*compliance*) demand end-to-end encryption.
3. **Re-encryption** — decrypt (to inspect and route), then encrypt again toward the backend. Two TLS sessions to manage.
4. **mTLS end-to-end** — *mutual TLS*: both sides show certificates, so servers know exactly which client they talk to. Basis of **zero trust**, the security idea "never trust the network; verify every caller".
*(mTLS: "Prerequisites" above.)*

**End-to-end encryption** — Data stays encrypted all the way from sender to final receiver, with nobody in the middle able to read it.

**Pros / Cons** — Advantages / disadvantages.

**Offload crypto** — *Crypto* = cryptography, the maths of encryption. It uses CPU time, so doing it once at the front saves backends effort.

**Nginx TLS configuration** — Nginx is a reverse proxy (see above). Lines in the sample:
- `server { ... }` — one virtual website. `listen 443 ssl http2;` — accept secure connections on port 443 with HTTP/2 (*note:* newer Nginx releases prefer a separate `http2 on;` line). `server_name api.example.com;` — which name this block answers.
- `ssl_certificate` / `ssl_certificate_key` — paths of the certificate chain (`fullchain.pem`) and the *private key* (`privkey.pem`), the secret half of the certificate that must never leak.
- `ssl_protocols TLSv1.2 TLSv1.3;` — allow only these TLS versions (older ones are insecure).
- `ssl_ciphers ...` — the allowed *cipher suites*: recipes for key exchange and encryption. Names such as `ECDHE-RSA-AES128-GCM-SHA256` mean: ECDHE (a key-agreement method), RSA/ECDSA (signature types), AES or CHACHA20-POLY1305 (the scrambling algorithms), SHA (a fingerprinting algorithm). "Mozilla Intermediate" is a recommended safe list from Mozilla.
- `ssl_prefer_server_ciphers off;` — let the client choose among allowed suites.
- **Session resumption** — reconnecting clients skip the full handshake. `ssl_session_cache shared:SSL:10m;` keeps a 10-megabyte cache shared by all workers; `ssl_session_timeout 1d;` remembers for 1 day; `ssl_session_tickets off;` avoids a mechanism that weakens **perfect forward secrecy** (the property that stealing a server key later does not let attackers decrypt *past* recordings).
- **HSTS** — `add_header Strict-Transport-Security "max-age=63072000" always;` tells browsers to use only HTTPS for this site for 63,072,000 seconds (2 years).
- `location /api/ { proxy_pass http://backend_pool; ... }` — requests whose path begins `/api/` are forwarded to the pool named `backend_pool`.
- `proxy_http_version 1.1;` and `proxy_set_header Connection "";` — use HTTP/1.1 with *keep-alive* (reuse connections) to backends.
- `proxy_set_header Host $host;` — pass the original website name. `X-Real-IP $remote_addr` and `X-Forwarded-For $proxy_add_x_forwarded_for` — pass the real client's IP address (otherwise backends only see the proxy). `X-Forwarded-Proto $scheme` — tells backends whether the user used `http` or `https`. Words starting with `$` are Nginx *variables*; `#` begins a comment.

</details>

TLS can be terminated at different points in the request path, each with distinct security and performance trade-offs.

```
Strategy 1: Edge Termination (most common)
  Client → [TLS] → Load Balancer/CDN → [HTTP] → Backend
  
  Pros:  Central certificate management, offloads crypto from backends,
         backends see plaintext (easier debugging, logging)
  Cons:  Traffic between LB and backend is unencrypted (trust the internal network)
  
Strategy 2: Passthrough (TLS tunnel)
  Client → [TLS] → Load Balancer (routes by SNI only) → [TLS] → Backend
  
  Pros:  End-to-end encryption, backend sees the real TLS session
  Cons:  L7 LB cannot inspect HTTP content; routes by Server Name Indication (SNI)
         only; backend must manage its own certificates
  Use:   Financial/compliance requirements, mTLS from client to backend

Strategy 3: Re-encryption (Terminate + Re-Encrypt)
  Client → [TLS] → Load Balancer → [TLS] → Backend
  
  Pros:  L7 LB can inspect and route; internal traffic also encrypted
  Cons:  Two TLS sessions, certificate management at LB AND backend
  Use:   Service mesh (Istio terminates client TLS, re-encrypts with mTLS to pods)

Strategy 4: mTLS End-to-End
  Client → [mTLS] → API Gateway → [mTLS] → Service A → [mTLS] → Service B
  
  mTLS: Both sides present certificates (client AND server)
  Provides: Identity verification of clients, not just servers
  Use:   Zero-trust network, microservice-to-microservice auth (Chapter 15)
```

**TLS termination at the API gateway with certificate automation:**

```nginx
# Nginx TLS termination with Let's Encrypt (Certbot)
server {
    listen 443 ssl http2;
    server_name api.example.com;
    
    # Certificate managed by cert-manager or Certbot
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    
    # Modern TLS configuration (Mozilla Intermediate)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;  # Let client choose (TLS 1.3 does this anyway)
    
    # Session resumption (avoids full handshake on reconnect)
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;  # Disable for perfect forward secrecy
    
    # HSTS: tell browsers to always use HTTPS for this domain
    add_header Strict-Transport-Security "max-age=63072000" always;
    
    # Proxy to backend (HTTP, internal network)
    location /api/ {
        proxy_pass http://backend_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection "";  # Enable keepalive to backend
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

### 7. API Gateway: Policy Enforcement Layer

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**API gateway / policy enforcement point** — The doorway that every API request passes through, where rules (*policies*) are checked: who are you, are you allowed, are you calling too much, is the request sane. *(API gateway: title section above.)* *Cross-cutting concerns* are jobs every service needs (login checks, logging, limits); doing them once at the gateway means backends do not repeat them. *API surface* = all the endpoints you expose.

**Authentication offloading** — Moving the login/identity check from many backends to one gateway. *(Authentication vs authorization: "Mental Model" above.)*

**Declarative configuration** — Describing the *desired result* in a data file (what to have) instead of writing the steps (how). The Kong file below is declarative YAML. *(YAML: "Health Checking" above.)* Python labelled the block, but its content is YAML.

**Kong config terms** — `services` = backends the gateway fronts, each with a `name` and `url`; `routes` = rules mapping paths/methods to a service (`paths: ["/api/v1/products"]`, `methods: ["GET","POST","PUT"]`); `plugins` = add-on features switched on per service:
- **jwt** — validate JWT tokens. A **JWT (JSON Web Token)** has three parts: a header, a set of *claims* (statements like user ID, expiry), and a *signature* proving nobody altered it. `key_claim_name: kid` names the field that identifies which key to use (*kid = key ID*); `claims_to_verify: [exp, nbf]` check *exp* (expiry time) and *nbf* (not valid before this time); `uri_param_names: []` forbids tokens in the URL; `secret_is_base64: false` says how the secret is encoded.
- **rate-limiting** — `minute: 1000` and `hour: 50000` cap requests per *consumer* (a registered caller); `policy: redis` keeps the counters in **Redis** (a fast shared in-memory store) so all gateway copies count together instead of each counting separately; `redis_host`/`redis_port` say where Redis is; `fault_tolerant: true` means "if Redis is down, let traffic through" — called **failing open** (the opposite, *failing closed*, blocks everything when unsure). Failing open favours availability but loses protection.
- **request-size-limiting** — reject huge requests: `allowed_payload_size: 10` is 10 MB (megabytes); `require_content_length: true` requires the client to declare size up front.
- **proxy-cache** — remember responses: `response_code` which status codes to store, `request_method` which verbs, `cache_ttl: 300` keep for 300 s (5 min), `strategy: memory` store in the gateway's RAM (or in Redis to share).

**RSA, public/private keys, JWKS, key rotation** — In *public-key cryptography* each party has a secret *private key* and a shareable *public key*. A token signed with the private key can be verified by anyone holding the public key. **RSA** is one such scheme. **JWKS (JSON Web Key Set)** is a published list of the public keys; *key rotation* means replacing keys regularly, so the gateway re-fetches the list if it sees an unknown `kid`.

**Go code in the JWT middleware** — *(Go basics: "Health Checking" and "Connection Draining" above.)* New pieces:
- **Middleware** — code wrapping a handler: it runs before (and after) the real handler. `func (m *JWTMiddleware) Authenticate(next http.Handler) http.Handler` takes the next handler and returns a new one that first checks the token. `http.HandlerFunc(func(w, r){...})` turns a function into a handler; `next.ServeHTTP(w, r)` passes the request on.
- `type Claims struct { ... }` — a *struct* (record type with named fields). Each field carries a small *tag* written in backticks, such as `json:"sub"`, that says which JSON field the value comes from (`sub` = subject = the user). Listing `jwt.RegisteredClaims` inside it adds the standard token fields (expiry, audience, and so on).
- `map[string]interface{}` — a lookup table from text to values of any type; `[]string` — list of text.
- `r.Header.Get("Authorization")` — read a header; `http.Error(w, msg, http.StatusUnauthorized)` — reply with **401 Unauthorized** (identity not proven).
- `strings.SplitN(authHeader, " ", 2)` — split at the first space into at most 2 pieces ("Bearer", token); `strings.ToLower` lowercases.
- `jwt.ParseWithClaims(token, &Claims{}, func(token) (interface{}, error){...})` — parse the token and call the supplied function to choose the verifying key. `token.Method.(*jwt.SigningMethodRSA)` is a *type assertion* ("is it really of this type?", with `ok` reporting yes/no).
- **Never accept the `none` algorithm** — a classic attack where a forged token claims "no signature needed"; always check the algorithm.
- `fmt.Errorf(...)` builds an error message; `if x, ok := ...; !ok` handles the failure case.
- **Audience / issuer** — `aud` says who the token is meant for; `iss` says who issued it. Both must match. *Note:* the sample checks `Audience[0]` (it would crash on an empty list) and never actually compares the issuer; real code should check both.
- `context.WithValue(...)` and `r.WithContext(...)` attach data (the user ID) to the request's context for later code; `r.Header.Set` adds `X-User-ID`-style headers; `r.Header.Del("Authorization")` removes the token before forwarding. Backends then *trust* these headers, which is safe only if the gateway strips any such headers a client itself tries to send.

**Circuit breaker** — A guard that stops calling a failing service. Like a household breaker: when too much fails it "trips" open and calls fail instantly, saving resources.
- **Closed** = normal; **Open** = blocked (fail fast, don't even try); **Half-open** = after a cool-down, let a trial ("probe") request through; if it works, close; if not, open again.
- *Fast-fail* = reply with an error immediately instead of waiting for a doomed request.
- *Cascade:* without a breaker, thousands of requests queue against a dead service.

**Go code in the circuit breaker** — `type State int` plus `const ( StateClosed State = iota ... )` defines named numbers (`iota` counts 0, 1, 2); `errors.New("...")` makes an error value; `sync.Mutex` with `mu.Lock()` / `mu.Unlock()` is a *mutex* (a lock that lets only one goroutine at a time touch the shared fields, preventing *race conditions*, bugs from simultaneous access); `defer cb.mu.Unlock()` unlocks when the function ends; `time.Duration` is a length of time; `time.Now().Before(t)` asks "is it earlier than t?"; `switch cb.state { case StateOpen: ... }` chooses code by value; `Execute(fn func() error)` accepts a function to run under protection; `(cb *CircuitBreaker)` makes `Execute` a method on the breaker; `failureThreshold` = number of failures that trip it; `successThreshold` = successes needed to close again. *Note:* the sample lets every request through in half-open state (not just one) and never uses `halfOpenTimeout`; production libraries are stricter.

</details>

The API gateway is the policy enforcement point for your entire API surface. It sits between the load balancer and your backend services, handling cross-cutting concerns so backends don't need to.

#### Authentication Offloading

```python
# Kong API Gateway plugin configuration (declarative YAML)
# kong.yml

services:
  - name: products-service
    url: http://products-service:8080
    routes:
      - name: products-route
        paths: ["/api/v1/products"]
        methods: ["GET", "POST", "PUT"]
    
    plugins:
      # JWT validation — performed at gateway, not at service
      - name: jwt
        config:
          key_claim_name: kid             # Key ID claim in JWT header
          claims_to_verify: [exp, nbf]    # Verify expiry and not-before
          uri_param_names: []             # Only Authorization header, no query param
          secret_is_base64: false
      
      # Rate limiting per consumer (authenticated user)
      - name: rate-limiting
        config:
          minute: 1000        # 1000 requests per minute per consumer
          hour: 50000         # 50,000 per hour
          policy: redis       # Distributed counter (not per-node)
          redis_host: redis-cluster
          redis_port: 6379
          fault_tolerant: true  # If Redis unavailable, allow traffic (fail open)
      
      # Request size limiting
      - name: request-size-limiting
        config:
          allowed_payload_size: 10  # MB
          require_content_length: true
      
      # Response caching
      - name: proxy-cache
        config:
          response_code: [200, 301, 404]
          request_method: ["GET", "HEAD"]
          cache_ttl: 300           # 5 minutes
          strategy: memory         # or redis for distributed cache
```

#### JWT Validation at the Gateway Layer

```go
// API Gateway JWT middleware (standalone Envoy/custom gateway)
package middleware

import (
    "context"
    "fmt"
    "net/http"
    "strings"
    "time"
    
    "github.com/golang-jwt/jwt/v5"
)

type Claims struct {
    UserID    string   `json:"sub"`
    Email     string   `json:"email"`
    Roles     []string `json:"roles"`
    TenantID  string   `json:"tenant_id"`
    jwt.RegisteredClaims
}

type JWTMiddleware struct {
    publicKeys map[string]interface{}  // kid → public key (JWKS)
    audience   string
    issuer     string
}

func (m *JWTMiddleware) Authenticate(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Extract token from Authorization header
        authHeader := r.Header.Get("Authorization")
        if authHeader == "" {
            http.Error(w, `{"error":"missing_authorization"}`, http.StatusUnauthorized)
            return
        }
        
        parts := strings.SplitN(authHeader, " ", 2)
        if len(parts) != 2 || strings.ToLower(parts[0]) != "bearer" {
            http.Error(w, `{"error":"invalid_authorization_format"}`, http.StatusUnauthorized)
            return
        }
        tokenString := parts[1]
        
        // Parse and validate JWT
        token, err := jwt.ParseWithClaims(
            tokenString,
            &Claims{},
            func(token *jwt.Token) (interface{}, error) {
                // Verify signing algorithm (NEVER accept 'none' algorithm)
                if _, ok := token.Method.(*jwt.SigningMethodRSA); !ok {
                    return nil, fmt.Errorf("unexpected signing method: %v",
                        token.Header["alg"])
                }
                
                // Look up public key by key ID (kid) from JWKS
                kid, ok := token.Header["kid"].(string)
                if !ok {
                    return nil, fmt.Errorf("missing key ID in token header")
                }
                
                key, exists := m.publicKeys[kid]
                if !exists {
                    // Refresh JWKS if kid not found (key rotation)
                    m.refreshJWKS()
                    key, exists = m.publicKeys[kid]
                    if !exists {
                        return nil, fmt.Errorf("unknown key ID: %s", kid)
                    }
                }
                return key, nil
            },
        )
        
        if err != nil || !token.Valid {
            http.Error(w, `{"error":"invalid_token"}`, http.StatusUnauthorized)
            return
        }
        
        claims, ok := token.Claims.(*Claims)
        if !ok {
            http.Error(w, `{"error":"invalid_claims"}`, http.StatusUnauthorized)
            return
        }
        
        // Validate audience and issuer
        if claims.Audience[0] != m.audience {
            http.Error(w, `{"error":"invalid_audience"}`, http.StatusUnauthorized)
            return
        }
        
        // Propagate validated identity to downstream services
        // Backend services trust these headers (they come from authenticated gateway)
        r = r.WithContext(context.WithValue(r.Context(), "user_id", claims.UserID))
        r.Header.Set("X-User-ID", claims.UserID)
        r.Header.Set("X-User-Email", claims.Email)
        r.Header.Set("X-Tenant-ID", claims.TenantID)
        r.Header.Set("X-User-Roles", strings.Join(claims.Roles, ","))
        
        // Remove the JWT from the request before forwarding to backend
        // (backends don't need to re-validate; trust the gateway headers)
        r.Header.Del("Authorization")
        
        next.ServeHTTP(w, r)
    })
}
```

#### Circuit Breaking at the Gateway

```go
// Circuit breaker with three states: Closed, Open, Half-Open
package circuitbreaker

import (
    "errors"
    "sync"
    "time"
)

type State int

const (
    StateClosed   State = iota // Normal operation: requests pass through
    StateOpen                   // Failures exceeded threshold: block all requests
    StateHalfOpen              // Testing recovery: allow one request through
)

var ErrCircuitOpen = errors.New("circuit breaker is open")

type CircuitBreaker struct {
    mu sync.Mutex
    
    state          State
    failureCount   int
    successCount   int
    lastFailureAt  time.Time
    nextHalfOpenAt time.Time
    
    // Configuration
    failureThreshold  int           // Open after N consecutive failures
    successThreshold  int           // Close after N consecutive successes in half-open
    timeout           time.Duration // Time in Open state before trying half-open
    halfOpenTimeout   time.Duration // Max time to wait in half-open state
}

func NewCircuitBreaker(failureThreshold, successThreshold int,
    timeout, halfOpenTimeout time.Duration) *CircuitBreaker {
    return &CircuitBreaker{
        failureThreshold: failureThreshold,
        successThreshold: successThreshold,
        timeout:          timeout,
        halfOpenTimeout:  halfOpenTimeout,
    }
}

func (cb *CircuitBreaker) Execute(fn func() error) error {
    cb.mu.Lock()
    
    switch cb.state {
    case StateOpen:
        if time.Now().Before(cb.nextHalfOpenAt) {
            cb.mu.Unlock()
            return ErrCircuitOpen  // Fast-fail: don't even attempt the request
        }
        // Transition to half-open: allow one probe request
        cb.state = StateHalfOpen
        cb.successCount = 0
        cb.mu.Unlock()
        
    case StateHalfOpen:
        cb.mu.Unlock()
        // Half-open: allow the probe request through
        
    case StateClosed:
        cb.mu.Unlock()
    }
    
    // Execute the request
    err := fn()
    
    cb.mu.Lock()
    defer cb.mu.Unlock()
    
    if err != nil {
        cb.failureCount++
        cb.lastFailureAt = time.Now()
        cb.successCount = 0
        
        if cb.state == StateHalfOpen || cb.failureCount >= cb.failureThreshold {
            // Open the circuit
            cb.state = StateOpen
            cb.nextHalfOpenAt = time.Now().Add(cb.timeout)
        }
        return err
    }
    
    // Success
    cb.failureCount = 0
    if cb.state == StateHalfOpen {
        cb.successCount++
        if cb.successCount >= cb.successThreshold {
            cb.state = StateClosed  // Recovery confirmed: close circuit
        }
    }
    return nil
}
```

---

### 8. Netflix Zuul2: Adaptive Concurrency Limiting

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Concurrency** — How many requests are being handled *at the same moment*. **Concurrency limit** — a cap on that number; request number limit+1 is turned away. **Adaptive** — the cap changes by itself according to conditions.

**Fixed rate limit** — A cap on requests *per second* (e.g. 1000 RPS) that never changes. **RPS** = requests per second. Problem: when the server slows down, the same 1000 RPS means far more requests stuck waiting.

**GC pause, queue, OOM kill, cascade failure** — *GC pause* = a short freeze of a program while it cleans memory. *Queue* = waiting line of requests. *Memory exhaustion* = the machine runs out of RAM (working memory); the operating system then *OOM-kills* (out-of-memory kills) the program. When one server dies the others take its load and die too: a *cascade failure*. *(All three: "Why This Matters" above.)*

**Little's Law (L = λ × W)** — A simple, exact rule about any waiting-line system: the average number of requests *inside* the system (*L*) equals the average arrival rate (*λ*, "lambda", requests per second) times the average time each spends inside (*W*, seconds).
- *Example:* 1000 requests/s × 0.5 s = 500 requests inside at once. If latency rises from 50 ms to 500 ms at the same arrival rate, 10× as many are queued.
- *Why it matters:* to keep L safe when W grows, λ must shrink. New limit ≈ old limit × (W_min ÷ W_now).

**RTT / W_min / W′ / ratio** — Here *RTT* means the time one request takes. *W_min* = the shortest time ever observed (server at ease). *W′* = current average time. `ratio = W_min / W′` lies between 0 and 1: 1 means "as fast as ever", 0.5 means "twice as slow", 0.1 means "10× slower". The notation `∈ (0, 1]` means "greater than 0 and at most 1". `×` = multiply.

**Gradient** — In this code: a number saying how much to scale the limit. `gradient = min_rtt / (avg_rtt × tolerance)`; `rtt_tolerance = 1.5` allows 50% slowdown before shedding. It is *clamped* (forced into a range) between 0.5 and 1.5 to avoid wild swings. *Note:* because of this clamp, the later worked example of a gradient of 0.075 would really be limited to 0.5 in this exact code; the example shows the idea rather than the code's literal output.

**Smoothing** — Changing a value gradually: `new = old × 0.8 + target × 0.2`. This is the same idea as the EWMA (explained in "Load Balancing Algorithms" above) and avoids sudden jumps.

**Additive probing (`+ sqrt(limit)`)** — Adding a little extra each round so the limit can grow when things are healthy. `sqrt` = square root (e.g. √100 = 10).

**Load shedding / 429** — Deliberately rejecting some requests quickly to keep the system alive. The standard reply is **HTTP 429 Too Many Requests**, and the `Retry-After` header tells clients how long to wait.

**Python constructs used** — *(Python basics: "Load Balancing Algorithms" above.)*
- `import threading` and `self._lock = threading.Lock()` — a *lock* so only one *thread* (an independent line of execution inside a program) at a time changes shared numbers; `with self._lock:` holds it for the indented block.
- `float('inf')` — infinity, so any real measurement is smaller at first.
- `self._window_samples: list[Sample] = []` — an empty list; `.append(x)` adds an item.
- `[s for s in samples if s.success]` — a *list comprehension*: build a new list from the items that satisfy a condition. `sum(...) / len(...)` = average.
- `max(a, min(b, x))` — clamp x into [a, b]. `int(...)` drops the decimals; `//` divides and drops the remainder.
- Names starting with `_` mean "internal, don't touch". `@property` lets `limiter.limit` look like a field but run code.
- `acquire()` / `release()` — take a slot / give it back (like checking out a library book).
- `except Exception as e: ... raise` — catch an error, do cleanup, then re-throw it; `finally` always runs.
- **Accuracy notes (flagged):** the file imports only `dataclass` but uses `field`, so as written it would crash with a `NameError` (a missing import of `field`); and in `handle_request`, on an error both the `except` branch and the `finally` branch call `release`, double-counting. A fixed version would release exactly once.

**Netflix concurrency-limits** — Netflix's open-source library implementing these ideas; Zuul2 is the gateway that uses it. *(Zuul2: "Learning Objectives" above.)*

</details>

Netflix's Zuul2 API gateway implements gradient-based adaptive concurrency limiting — a more sophisticated alternative to fixed rate limits that automatically adjusts to backend capacity.

#### The Problem with Fixed Rate Limits

```
Fixed rate limit: 1000 RPS per endpoint
  
Normal operation: Backend handles 1000 RPS at 50ms latency
GC pause event: Backend slows to 500ms latency
  → 1000 RPS × 500ms = 500 concurrent requests queued
  → Queue grows faster than it drains
  → Memory exhaustion → OOM kill → cascade failure
  
The fixed rate limit was calibrated for normal conditions.
It doesn't account for reduced backend capacity during slowdowns.
```

#### Gradient-Based Concurrency Limiter

```python
"""
Netflix Adaptive Concurrency Limiter (simplified)
Based on: https://github.com/Netflix/concurrency-limits

Core insight: Use Little's Law to dynamically calculate
the optimal concurrency limit.

Little's Law: L = λ × W
  L = average number of requests in the system
  λ = average arrival rate (RPS)
  W = average time in system (latency)

If latency increases from W to W':
  To keep L stable (not grow queue): λ must decrease proportionally
  New limit = Old limit × (W_min / W')
  
  W_min = minimum observed latency (system at lowest load)
  W'    = current average latency
  ratio = W_min / W' ∈ (0, 1]
  
  ratio = 1.0: Current latency = historical minimum → full capacity
  ratio = 0.5: Current latency = 2× minimum → reduce limit by 50%
  ratio = 0.1: Current latency = 10× minimum → reduce limit by 90%
"""

import math
import threading
import time
from dataclasses import dataclass


@dataclass
class Sample:
    latency_ms: float
    inflight: int
    success: bool
    timestamp: float = field(default_factory=time.time)


class GradientConcurrencyLimiter:
    """
    Gradient-based adaptive concurrency limiter.
    
    Automatically adjusts the concurrency limit based on:
    1. Gradient: ratio of minimum observed RTT to current RTT
    2. Queue size: proactively shed load before queues grow
    """
    
    def __init__(
        self,
        initial_limit: int = 100,
        min_limit: int = 1,
        max_limit: int = 1000,
        smoothing: float = 0.2,        # EWMA smoothing for limit changes
        rtt_tolerance: float = 1.5,    # Allow 50% RTT increase before shedding
    ):
        self._limit = initial_limit
        self._min_limit = min_limit
        self._max_limit = max_limit
        self._smoothing = smoothing
        self._rtt_tolerance = rtt_tolerance
        
        self._inflight = 0
        self._min_rtt_ms = float('inf')
        self._current_rtt_ms = 0.0
        
        self._lock = threading.Lock()
        self._window_samples: list[Sample] = []
        self._window_start = time.time()
        self._window_duration = 1.0  # 1 second measurement window
    
    def acquire(self) -> bool:
        """
        Try to acquire a slot. Returns True if allowed, False if rejected.
        Call release() after the request completes.
        """
        with self._lock:
            if self._inflight >= self._limit:
                return False  # Reject: at or over limit
            self._inflight += 1
            return True
    
    def release(self, latency_ms: float, success: bool):
        """Call after request completes."""
        with self._lock:
            self._inflight -= 1
            
            sample = Sample(
                latency_ms=latency_ms,
                inflight=self._inflight,
                success=success,
            )
            self._window_samples.append(sample)
            
            # Update min RTT (ignore failed requests)
            if success and latency_ms < self._min_rtt_ms:
                self._min_rtt_ms = latency_ms
            
            # Recalculate limit at end of measurement window
            now = time.time()
            if now - self._window_start >= self._window_duration:
                self._update_limit()
                self._window_samples = []
                self._window_start = now
    
    def _update_limit(self):
        """Recalculate concurrency limit based on gradient."""
        if not self._window_samples:
            return
        
        # Average RTT for this window
        successful = [s for s in self._window_samples if s.success]
        if not successful:
            # All requests failed: aggressively reduce limit
            new_limit = max(self._min_limit, self._limit // 2)
            self._limit = int(self._limit * (1 - self._smoothing) +
                             new_limit * self._smoothing)
            return
        
        avg_rtt = sum(s.latency_ms for s in successful) / len(successful)
        self._current_rtt_ms = avg_rtt
        
        # Gradient: ratio of minimum (no-load) RTT to current RTT
        # Higher gradient → closer to no-load → can increase limit
        # Lower gradient → current latency degraded → reduce limit
        gradient = self._min_rtt_ms / (avg_rtt * self._rtt_tolerance)
        gradient = max(0.5, min(1.5, gradient))  # Clamp to prevent instability
        
        # New limit: current limit × gradient
        # + small additive term to allow probing higher limits
        new_limit = self._limit * gradient + math.sqrt(self._limit)
        
        # EWMA smoothing: don't change limit abruptly
        smoothed_limit = (
            self._limit * (1 - self._smoothing) +
            new_limit * self._smoothing
        )
        
        self._limit = int(max(self._min_limit,
                          min(self._max_limit, smoothed_limit)))
    
    @property
    def limit(self) -> int:
        return self._limit
    
    @property
    def inflight(self) -> int:
        return self._inflight


# Usage in API gateway handler
limiter = GradientConcurrencyLimiter(initial_limit=100)

def handle_request(request):
    if not limiter.acquire():
        # Shed load: return 429 immediately without calling backend
        return Response(429, {"error": "too_many_requests", 
                              "retry_after": "1"})
    
    start = time.time()
    try:
        response = call_backend(request)
        return response
    except Exception as e:
        limiter.release(
            latency_ms=(time.time() - start) * 1000,
            success=False
        )
        raise
    finally:
        limiter.release(
            latency_ms=(time.time() - start) * 1000,
            success=True
        )
```

**Why gradient-based limits outperform fixed limits:**

```
Scenario: Backend normally handles 1000 RPS at 20ms latency.
  Minimum RTT (no load): 15ms
  Normal RTT: 20ms
  Gradient: 15/20 = 0.75 (slightly below 1 → slight limit reduction)
  Limit: 100 × 0.75 + sqrt(100) = 85 (healthy — allows probing)

Database slowdown: Backend latency spikes to 200ms.
  Gradient: 15/200 = 0.075 (severely degraded)
  New limit: 100 × 0.075 + sqrt(100) = 17.5 → limit ≈ 18
  
  System automatically sheds 82% of traffic, returning 429
  Queue: 18 concurrent × 200ms = 3.6 seconds of work in flight (manageable)
  
  With fixed 1000 RPS limit:
  1000 RPS × 200ms = 200 concurrent → 200,000ms of queued work
  Queue grows unboundedly → OOM → cascade failure
  
Database recovers: Latency returns to 20ms.
  Gradient recovers toward 1.0
  Limit gradually increases back to ~100 over 5-10 seconds
  Traffic automatically recovers without manual intervention
```

---

### 9. Request Routing Patterns

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Request routing** — Choosing which backend handles each request using information in it. *(Introduced above.)*

**Path-based routing** — Choosing by URL path prefix: `/api/v1/products` → products servers, `/api/v1/orders` → orders servers. A *prefix* is the beginning part of a string.

**Nginx configuration pieces** *(Nginx: "Health Checking", "TLS Termination" above)* — `upstream name { ... }` defines a pool; `least_conn;` picks the server with fewest connections (the least-connections algorithm from "Load Balancing Algorithms"); `keepalive 32;` keeps up to 32 idle connections open for reuse (*persistent connections*); `server { listen 443 ssl http2; ... }` defines the public listener; `location /api/v1/orders { proxy_pass http://orders_pool; }` forwards matching paths to a pool; `location / { return 404 '{"error":"not_found"}'; }` is the default catch-all returning **404 Not Found**.

**Canary deployment** — Releasing a new version to a small share of users first. *(Explained in "Visual Explanation" above.)* The canary pool has the new version, the stable pool the proven one.

**Weighted routing** — Splitting traffic by percentage: `weight=95` vs `weight=5`.

**`split_clients`** — An Nginx module that divides requests by hashing a text key (here client IP + URL + browser *User-Agent*, a header naming the browser) and assigning a fixed percentage to a pool: `5% canary_pool; * stable_pool;` where `*` means "everyone else" and the variable `$backend_pool` receives the chosen name. Hashing makes the split *deterministic*: the same key always goes to the same pool. *Note:* the sample defines upstream-level weights that this method does not use; they are alternatives.

**Envoy weighted clusters** — Envoy's native way: lines like `weighted_clusters: clusters: - name: stable_cluster, weight: 95` split by weight. A *cluster* is Envoy's word for a pool. The `#` lines are comments showing an alternative. (`-` at line start begins a list item in YAML.)

**Header-based routing / feature flags** — Choosing a backend by a header's value. A *feature flag* is a switch that turns a new feature on for selected users only (e.g. employees), without releasing it to all. The sample sends requests with `X-Internal-User: true` or `X-Beta-User: true` to the canary pool.

**Envoy route configuration terms** — `route_config` = the routing table; `virtual_hosts` = sets of rules per website name; `domains: ["api.example.com"]` = which names; `routes` = ordered rules (first match wins); `match: prefix: "/api/"` = path begins with this; `headers: - name: ... exact_match: "true"` = header must equal exactly this; `route: cluster: canary_cluster` = where to send. The last rule has no header condition so catches everyone else. The block is labelled Python but contains YAML.

</details>

#### Path-Based Routing

```nginx
# Nginx: path-based routing to different service pools
upstream products_pool {
    least_conn;
    server products1:8080;
    server products2:8080;
    server products3:8080;
    keepalive 32;  # Persistent connections to backends
}

upstream orders_pool {
    least_conn;
    server orders1:8080;
    server orders2:8080;
    keepalive 32;
}

upstream users_pool {
    server users1:8080;
    server users2:8080;
    keepalive 32;
}

server {
    listen 443 ssl http2;
    
    # Route by path prefix
    location /api/v1/products {
        proxy_pass http://products_pool;
    }
    
    location /api/v1/orders {
        proxy_pass http://orders_pool;
    }
    
    location /api/v1/users {
        proxy_pass http://users_pool;
    }
    
    # Default: 404
    location / {
        return 404 '{"error":"not_found"}';
    }
}
```

#### Canary Deployment via Weighted Routing

```nginx
# Nginx: canary deployment (5% to new version, 95% to stable)
upstream stable_pool {
    server stable1:8080 weight=95;
    server stable2:8080 weight=95;
}

upstream canary_pool {
    server canary1:8080 weight=5;
}

# Split traffic using split_clients module (Nginx)
split_clients "${remote_addr}${request_uri}${http_user_agent}" $backend_pool {
    5%     canary_pool;
    *      stable_pool;
}

# Or use Envoy's weighted cluster routing (more flexible):
# routes:
#   - match:
#       prefix: "/api/"
#     route:
#       weighted_clusters:
#         clusters:
#           - name: stable_cluster
#             weight: 95
#           - name: canary_cluster
#             weight: 5
```

#### Header-Based Routing (Feature Flags)

```python
# Envoy filter chain: route by header value
# config/envoy.yaml (simplified route configuration)
route_config:
  virtual_hosts:
    - name: api
      domains: ["api.example.com"]
      routes:
        # Internal users (with X-Internal-User: true) → canary
        - match:
            prefix: "/api/"
            headers:
              - name: "X-Internal-User"
                exact_match: "true"
          route:
            cluster: canary_cluster
        
        # Beta users (with X-Beta-User: true) → canary
        - match:
            prefix: "/api/"
            headers:
              - name: "X-Beta-User"
                exact_match: "true"
          route:
            cluster: canary_cluster
        
        # Everyone else → stable
        - match:
            prefix: "/api/"
          route:
            cluster: stable_cluster
```

---

### 10. Reverse Proxy vs API Gateway vs Service Mesh Ingress

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Reverse proxy** — A server standing in front of backends, receiving requests and passing them on. It does traffic distribution, TLS termination, *compression* (shrinking responses so they download faster), *static file serving* (sending unchanging files such as images directly), basic access control, and connection pooling. It does **not** inspect tokens or keep global counts.

**API gateway** — Adds *policy*: authentication (JWT, API keys, OAuth2), authorization (RBAC), rate limits, request/response transformation, *versioning* (supporting `/v1` and `/v2` side by side), a *developer portal* (a website where outside programmers read docs and get keys), and *analytics* (usage statistics). It handles **north-south** traffic: requests coming from outside (clients) into the system.

**Service mesh ingress** — The controlled entrance into a service mesh, e.g. Istio IngressGateway or Linkerd. It terminates external mTLS, applies traffic rules for traffic *inside* the mesh, supports canaries there, and injects *distributed tracing* (follow one request across many services) information. **East-west** traffic means service-to-service calls inside the system, the opposite direction to north-south. *(Service mesh, sidecars, mTLS: "Prerequisites" above.)*

**Cost / overhead** — The extra time each layer adds to every request: about 100 µs (microseconds, millionths of a second) for a plain reverse proxy, 1–5 ms for a gateway doing JWT validation and Redis rate limiting, about 500 µs for a mesh ingress. *(ms, µs: "L4 vs L7" above.)*

**Multi-tenant SaaS** — *SaaS (Software as a Service)* is software rented over the Internet (e.g. Slack). *Multi-tenant* means many customers ("tenants") share the same running system, so one customer's heavy use must not harm others. **API monetization** — charging for API usage.

**ARR (Annual Recurring Revenue)** — A company's yearly subscription income, used here as a rough size indicator: "<$1M ARR" means a small company, for which a simple setup is enough.

**Service discovery** — Automatic lookup of where services are running. *(Explained in "Connection Draining" above.)*

**Layering patterns** — *Small:* Nginx + app-level auth. *Medium:* ALB → Kong → services. *Large:* global LB → Envoy → Kong → Istio ingress → services. Rule: add a layer only when the problem it solves is real.

**Product names** — *Nginx*, *HAProxy*, *Kong*, *AWS API GW*, *Apigee*, *Istio*, *Linkerd*, *Envoy*: all defined in "Visual Explanation: Full Edge Architecture Stack" above.

</details>

These three components are often confused. Each has a distinct responsibility:

```
Reverse Proxy (Nginx, HAProxy):
  Responsibility: Traffic distribution + TLS termination
  Location: Between internet and application tier
  Features: Load balancing, SSL/TLS, compression, static file serving,
            basic access control, connection pooling
  Does NOT do: JWT validation, API key management, request transformation,
               distributed rate limiting, service discovery
  Cost: Very low overhead (~100µs per request)
  When: Simple setups, static sites, a single backend application

API Gateway (Kong, AWS API GW, Apigee, custom):
  Responsibility: Policy enforcement for APIs
  Location: Between reverse proxy and backend services
  Features: Authentication (JWT, API keys, OAuth2), authorization (RBAC),
            rate limiting (per user/key/IP), request/response transformation,
            versioning, developer portal, analytics
  Does NOT do: Service-to-service traffic (only north-south: client → service)
  Cost: Medium overhead (~1-5ms per request for JWT validation, Redis rate limit)
  When: Public APIs with developer access, multi-tenant SaaS, API monetization

Service Mesh Ingress (Istio IngressGateway, Linkerd Gateway):
  Responsibility: Controlled entry into the service mesh
  Location: Between API gateway and mesh interior
  Features: mTLS termination from external, traffic policies for mesh-internal traffic,
            canary deployments within the mesh, distributed tracing injection
  Does NOT do: Business-level auth (that's the API gateway's job)
  Cost: Low overhead (Envoy-based, ~500µs per request)
  When: Kubernetes clusters with Istio/Linkerd, complex east-west traffic policies

Correct layering:
  Internet → [CDN/Anycast] → [L7 LB] → [API Gateway] → [Service Mesh Ingress] → [Services]
  
  Not every system needs every layer:
  Small: [Nginx LB + auth middleware in app] ← totally valid for <$1M ARR
  Medium: [ALB] → [Kong] → [Services] ← common pattern for growing platforms
  Large: [Global LB] → [Envoy Proxy] → [Kong] → [Istio Ingress] → [Services]
```

---

## Step-by-Step Execution: Request Lifecycle Through the Full Edge Stack

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Request lifecycle / trace** — The complete life story of one request, from the user's click to the final response and back. Following one request step by step ("tracing" it) is the best way to see how all the edge components fit together. *(Request/response: title section above.)*

**`GET /api/v1/products/42`** — A web request: the verb `GET` (fetch), then the path. `/api/v1/` means "API version 1", `products` is the kind of thing, and `42` is the ID of the one product wanted.

**DNS resolution** — Converting the name `api.example.com` into an IP address by asking DNS. The answer, `104.16.0.1`, is a Cloudflare *Anycast* IP, so the user's packets are carried to the nearest Cloudflare PoP. *(DNS, Anycast, PoP, BGP: explained in earlier sections above.)*

**ISP; 5ms RTT** — The user's Internet provider routes to the Sydney PoP. *RTT* (round-trip time) of 5 ms means 5 thousandths of a second there-and-back.

**TCP SYN and TLS 1.3 handshake** — The first message to open a TCP connection, then the TLS set-up. TLS 1.3 (the current version) needs only **1 RTT**. So 2 RTTs (TCP + TLS) × 5 ms = 10 ms before the real request can be sent, versus 160 ms × 2 = 320 ms going straight to the US. *(Handshakes: "Prerequisites"/"Global Load Balancing" above.)*

**HTTP/2 request** — The request arrives over the modern multi-stream version of HTTP.

**Cache check: miss** — The edge looks for a saved copy; none exists because the data is *dynamic* (changes per request/user), so it must go to the origin.

**WAF rules** — A *Web Application Firewall* blocks attack-like requests. Examples named: **SQL injection** (an attacker smuggles database commands into a form field to steal or change data), **XSS (Cross-Site Scripting)** (planting malicious scripts into web pages seen by other users), and the **OWASP Top 10** (OWASP is a non-profit; its "Top 10" is the well-known list of the ten most common web security risks). `PASS` = nothing suspicious.

**DDoS check / blocklist** — Is the sender's IP address on a list of known bad addresses? *(DDoS: "Visual Explanation" above.)*

**Cloudflare's backbone network** — Cloudflare's own private high-speed links between its sites, faster and steadier than the public Internet.

**AWS ALB (Application Load Balancer)** — Amazon's managed L7 load balancer. Steps here: *terminates TLS* (decrypts; the traffic had been re-encrypted by Cloudflare to protect the hop); runs *health checks*; routes by **Host** header to a **target group** (ALB's name for a pool of backends); uses the **least outstanding requests** algorithm (pick the target with the fewest requests currently awaiting an answer, a cousin of least connections).

**Kong (API gateway) steps:**
- **JWT validation** — extract the `Bearer` token, verify its *signature* against public keys from the **JWKS endpoint** (a URL publishing them; "cached" means saved locally so it is not fetched every time), check the *claims*: **exp** (expiry), **aud** (audience), **iss** (issuer). The decoded token says who the user is (`user_id`), their `roles`, and their `tenant` (the customer company). *(JWT: "API Gateway" above.)*
- **Rate limiting with Redis `INCR`** — `INCR` is a Redis command meaning "add 1 to this counter and tell me the new value". Keys such as `rate:user:u123:products:minute` are counters per user/endpoint/minute. `47 (< 1000 limit)` means the 47th request this minute, under the cap. A second counter does the same per tenant. *(Redis: "Health Checking" above.)*
- **Request transformation** — add headers (`X-User-ID`, `X-Tenant-ID`, `X-Request-ID`, a unique ID that lets all logs for this request be found together, called a *trace ID*) and remove `Authorization`.
- **Route selection / circuit breaker CLOSED** — choose the products-v1 service; the breaker is in normal (closed) state.

**Istio IngressGateway step** — verifies Kong's certificate (mTLS, so it knows the caller is really the gateway), re-encrypts for the next hop, and applies 95%/5% canary routing to pick a pod like `products-service-stable-7d6f8b-pod3` (name = service + version + a random ID).

**Envoy sidecar** — The helper proxy beside each pod that does the mTLS for it. *(Sidecar: "Prerequisites" above.)*

**SQL / `SELECT * FROM products WHERE id=42 AND tenant=acme`** — *SQL* is the language used to ask relational databases for data. This line means: "get every column (`*`) from the table `products` for the row whose id is 42 belonging to tenant acme". A *table* is rows and columns of data. **Redis L2 HIT** — the product was found in the second-level cache in Redis, answered in 0.2 ms without hitting the database. *Cache hit* = found; *L2* = second cache level.

**Latency breakdown** — Adding up where time goes: 10 + 30 + 8 + 1 + 40 = 89 ms. *Observed* = actually measured. *Direct* = no edge PoP.

</details>

Let's trace `GET /api/v1/products/42` from a client in Sydney to a backend in US-East-1 with a full edge stack:

```
Step 1: DNS Resolution (client in Sydney)
  Client: DNS resolve api.example.com
  Response: 104.16.0.1 (Cloudflare Anycast IP)
  BGP routing: Sydney ISP routes to Cloudflare Sydney PoP (5ms RTT)

Step 2: TLS Handshake at Cloudflare Sydney PoP
  Client → SYN → Cloudflare Sydney PoP (5ms RTT)
  TLS 1.3 handshake: 1 RTT = 5ms
  Total to first byte of request: 10ms (2 RTTs: TCP + TLS)
  Compare to US-East direct: 160ms × 2 RTTs = 320ms

Step 3: HTTP/2 Request at Cloudflare Edge
  Request arrives: GET /api/v1/products/42
  Cache check: miss (dynamic data)
  WAF rules: No SQL injection, XSS, OWASP top 10 patterns → PASS
  DDoS check: Client IP not in blocklist → PASS
  Forward to origin (US-East-1) via Cloudflare's backbone network

Step 4: Request arrives at AWS ALB (Regional L7 LB)
  ALB terminates TLS (re-encrypted by Cloudflare)
  Health check: All 3 API gateway instances → HEALTHY
  Routing: Host: api.example.com → API Gateway target group
  Algorithm: Least outstanding requests
  Selected: api-gateway-instance-2 (fewest in-flight requests)

Step 5: API Gateway (Kong) processes request
  a. JWT validation (5ms):
     Extract Bearer token from Authorization header
     Verify signature against JWKS endpoint (cached)
     Validate exp, aud, iss claims
     Decode: {user_id: "u123", roles: ["user"], tenant: "acme"}
  
  b. Rate limiting check (2ms):
     Redis INCR: rate:user:u123:products:minute → 47 (< 1000 limit)
     Redis INCR: rate:tenant:acme:products:minute → 1247 (< 10000 limit)
     Both pass
  
  c. Request transformation (0.1ms):
     Add: X-User-ID: u123
     Add: X-Tenant-ID: acme
     Add: X-Request-ID: req-7a9f2c (unique trace ID)
     Remove: Authorization header
  
  d. Route selection:
     Path: /api/v1/products/42
     Version: v1 → products-v1 service
     Circuit breaker: CLOSED (healthy)

Step 6: Service Mesh Ingress (Istio IngressGateway)
  mTLS termination: Verify Kong's certificate (identity: api-gateway)
  Re-encrypt with mTLS for products-service sidecar
  Traffic routing: 95% → stable pod pool, 5% → canary pool
  Selected: products-service-stable-7d6f8b-pod3

Step 7: Products Service backend (Pod)
  Receives request (mTLS decrypted by Envoy sidecar)
  Headers: X-User-ID, X-Tenant-ID, X-Request-ID available
  Application code: SELECT * FROM products WHERE id=42 AND tenant=acme
  Cache check: Redis L2 HIT → return cached product (0.2ms)

Step 8: Response path (reverse of request):
  Pod → Envoy sidecar (mTLS) → Istio Ingress → Kong (logs response)
  → ALB → Cloudflare backbone → Cloudflare Sydney PoP → Client

Total latency breakdown:
  Cloudflare edge (Sydney) ↔ Client: 10ms (TLS + network)
  Cloudflare → AWS ALB: 30ms (backbone, Sydney → US-East-1)
  ALB → Kong → Istio → Pod: 8ms (internal routing + JWT + rate limit)
  Products service (cache hit): 1ms
  Response return: 40ms (same path back)
  
  Total: ~89ms observed from Sydney client
  vs. 320ms+ without edge PoP (direct to US-East-1)
```

---

## Real-World Example: Cloudflare's Railgun and Origin Connect Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Real-world example** — A case study taken from a real company's design, to show the ideas working outside the textbook.

**Cloudflare** — A company that runs a huge global network of edge servers in front of websites, offering caching, security, and routing. *(Cloudflare, PoP, origin: explained in earlier sections above.)*

**Railgun / Origin Connect** — Names of Cloudflare technologies for connecting to your *origin* (your real servers) efficiently. Railgun is covered in the next subsection.

**Edge system** — Any system where software runs at the edge near users.

</details>

Cloudflare's architecture is one of the most studied edge systems. Their approach to origin connectivity illustrates several key principles.

### The Dynamic Content Problem

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Static vs dynamic content** — *Static* content never changes between users: images, style sheets (**CSS**, which controls how a page looks), and scripts (**JS**, JavaScript code that makes pages interactive). *Dynamic* content is generated per request or per user: API responses, your personal account page. *Caching* (storing a copy for reuse) works wonderfully for static content, but not for dynamic content because each answer is different.

**CDN** — A network of nearby servers that cache static content. *(Explained in "Why This Matters" above.)*

**Origin** — Your real server that must produce dynamic answers.

**TCP connection reuse / persistent connection pool** — Opening a new TCP + TLS connection costs several round trips. If the edge keeps already-open connections to the origin and reuses them for many users, each user's request skips that cost. "10,000 concurrent users might reuse 100 persistent connections": many users share few pipes, like many callers sharing a few phone lines. **Concurrent users** = users active at the same time.

**Argo Smart Routing** — Cloudflare measures several paths across its private network to the origin and picks the quickest, bypassing congested public Internet paths. "30% latency reduction" = responses arrive about 30% sooner. *(Argo: "Global Load Balancing" above.)*

**Railgun** — An older Cloudflare product: a persistent, encrypted link between origin and Cloudflare, plus a way of sending only the *differences* of repeated dynamic pages. *Note:* the chapter says it was deprecated and replaced by Cloudflare Tunnel. Railgun was indeed retired, but **Cloudflare Tunnel** is a related but different product (an outbound-only secure connection from your origin to Cloudflare, so you need not expose a public IP), not a feature-for-feature replacement.

**TCP slow-start** — TCP deliberately begins each new connection sending data slowly and speeds up only as it proves the path is clear. A brand-new connection is therefore slow at first; a reused, warmed-up connection is fast.

**Tunnel; persistent mTLS tunnel** — A long-lived private channel between two points. *mTLS* means both ends prove identity, so only your origin and Cloudflare can use it. *(mTLS: "Prerequisites" above.)* "No per-request handshake" means the set-up cost is paid once, not on every request.

**PoP → Origin arithmetic** — 5 ms (client to PoP) + 40 ms (backbone, reused connection) ≈ 45 ms, versus about 320 ms for a cold direct connection.

</details>

CDNs excel at caching static content (images, CSS, JS). Dynamic content (API responses, personalized pages) cannot be cached — it must be fetched from the origin on every request. For dynamic content, the edge provides:

1. **TCP connection reuse:** Instead of new TCP+TLS to origin per user request, maintain persistent connection pools from each PoP to the origin. A Frankfurt PoP with 10,000 concurrent users might reuse just 100 persistent connections to the origin.

2. **Argo Smart Routing:** Cloudflare probes multiple backbone paths between its PoP and the origin and routes via the fastest one — bypassing public internet congestion. Typical improvement: 30% latency reduction for dynamic content.

3. **Railgun (deprecated, now Cloudflare Tunnel):** A persistent encrypted tunnel between the origin and Cloudflare, eliminating repeated TLS handshakes and TCP slow-start for every origin request.

```
Without Cloudflare:
  Client → [public internet] → Origin (full RTT + TLS every time)

With Cloudflare:
  Client → Cloudflare PoP [5ms] → Cloudflare backbone → Origin PoP
  Cloudflare PoP → Origin: persistent mTLS tunnel (no per-request handshake)
  
  Client sees: 5ms to PoP (edge termination)
  PoP → Origin: 40ms (backbone, reused connection)
  Total: ~45ms vs ~320ms without edge
```

### Cloudflare Workers: Compute at the Edge

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Compute at the edge / Cloudflare Workers** — Normally only your own data centers run your program. *Cloudflare Workers* lets you upload small programs that Cloudflare runs *in all its 300+ cities*, right next to users, so logic such as "which origin should this user go to?" runs within a few milliseconds of them.
- **Cold start** — the delay before a program that has not run recently is ready to serve; under 5 ms here is very small.

**JavaScript and WebAssembly** — *JavaScript* is the language of web browsers (also used on servers). *WebAssembly (Wasm)* is a compact code format that lets languages like Rust or C run in the same sandboxes at high speed.

**JavaScript code in the sample:**
- `// ...` — a comment. `addEventListener('fetch', event => {...})` — "whenever a request (a *fetch* event) arrives, run this code". `event => {...}` is an *arrow function*, a short unnamed function.
- `event.respondWith(handleRequest(event.request))` — answer the event with whatever `handleRequest` produces.
- `async function` and `await` — *asynchronous* code: start a slow task (like a network call) and wait for it without freezing everything else.
- `const url = new URL(request.url)` — `const` creates a variable that will not be reassigned; `new URL(...)` parses a web address into parts (`url.hostname`, the site name).
- `request.cf` — Cloudflare-supplied extra information such as `cf.country`, the visitor's two-letter *country code* (AU Australia, NZ New Zealand, JP Japan, KR Korea, SG Singapore, IN India, DE Germany, FR France, GB Britain, NL Netherlands).
- `['AU','NZ',...].includes(cf.country)` — "is the country in this list?"; `if ... else if ... else` picks one branch. Result: users are *geo-routed* to an APAC, EU, or US origin.
- `request.headers.get('CF-Connecting-IP')` — reads the visitor's real IP address, added by Cloudflare.
- **Durable Objects** — Cloudflare's feature giving each named thing (here, each client IP) one single, consistent mini-server holding state, e.g. a counter. `idFromName`, `get`, and `fetch` look up that object and send it the request. It enables *distributed state* (shared counters).
- `new Response(JSON.stringify({...}), {status: 429, headers: {...}})` — build a reply: `JSON.stringify` converts an object to JSON text; `429` = Too Many Requests; `Retry-After: 1` tells the client to wait 1 s; `Content-Type: application/json` labels the body.
- `await fetch(new Request(url.toString(), request))` — forward the request to the chosen origin and wait for the reply.
- `modifiedResponse.headers.set('X-Served-By', ...)` — stamp extra headers on the answer; `return` sends it back.
- *Note:* the sample uses `env` without receiving it, so as written it would fail; Durable Objects need Cloudflare's newer "module" Worker format that passes `env` in.

**Edge-side rate limiting / API gateway logic** — Doing gateway jobs (limits, routing) at the edge instead of at your origin, so abusive traffic is stopped far from your servers. *(Rate limiting: "Prerequisites" above.)*

</details>

Cloudflare Workers runs JavaScript/WebAssembly at the edge, 300+ locations globally, with cold start < 5ms:

```javascript
// Cloudflare Worker: edge-side API gateway logic
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request))
})

async function handleRequest(request) {
  const url = new URL(request.url)
  
  // Geo-based routing: send APAC users to Singapore origin
  const cf = request.cf
  if (['AU', 'NZ', 'JP', 'KR', 'SG', 'IN'].includes(cf.country)) {
    url.hostname = 'api-apac.example.com'
  } else if (['DE', 'FR', 'GB', 'NL'].includes(cf.country)) {
    url.hostname = 'api-eu.example.com'
  } else {
    url.hostname = 'api-us.example.com'
  }
  
  // Edge-side rate limiting (using Durable Objects for distributed state)
  const clientIP = request.headers.get('CF-Connecting-IP')
  const rateLimitId = env.RATE_LIMITER.idFromName(clientIP)
  const rateLimiter = env.RATE_LIMITER.get(rateLimitId)
  
  const rateLimitResponse = await rateLimiter.fetch(request)
  if (rateLimitResponse.status === 429) {
    return new Response(JSON.stringify({error: 'rate_limit_exceeded'}), {
      status: 429,
      headers: {'Content-Type': 'application/json', 'Retry-After': '1'}
    })
  }
  
  // Forward to selected origin
  const response = await fetch(new Request(url.toString(), request))
  
  // Add edge-side headers
  const modifiedResponse = new Response(response.body, response)
  modifiedResponse.headers.set('X-Served-By', 'cloudflare-edge')
  modifiedResponse.headers.set('X-Origin-Region', url.hostname)
  
  return modifiedResponse
}
```

---

## Failure Scenarios

### Scenario 1: Health Check Flapping Cascade Failure

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario / incident / composite** — A *failure scenario* is a story of how a system broke, written so that we can learn. An *incident* is one such real outage. *Composite of documented incidents* means the writer combined features of several real cases rather than describing one exactly.

**E-commerce platform, 200 million users, sale** — An online shop; during a *sale* traffic jumps, so servers run hot.

**Pod / backend pod** — One running copy of the service. *(Pod: "Visual Explanation" above.)* "1 of 20" means one pod among twenty.

**GC pause** — A brief freeze while the program cleans memory. *(Defined in "Why This Matters" above.)* 300–600 ms is long enough to miss a health check. 

**`/healthz` and health check timeout** — The `/healthz` test URL and the maximum time the balancer waits for the answer (200 ms here). If the freeze lasts 500 ms the check fails even though the pod would recover moments later. *(Health checks: "Health Checking" above.)*

**ALB health-check settings** — `healthy_threshold=2` = 2 passes in a row to count healthy; `unhealthy_threshold=2` = 2 failures in a row to count unhealthy; `interval=5s` = check every 5 s. These mirror the `rise`/`fall` settings explained earlier.

**Flapping** — Switching back and forth between healthy and unhealthy. **Oscillates** = swings back and forth like a pendulum.

**Drain cycle** — The balancer removing a pod (dropping its in-flight requests) and re-adding it, repeatedly. Each cycle dropped ~500 requests. *(Draining: "Connection Draining" above.)*

**Surge / effective pool size** — A *surge* is a sudden jump in load. The *effective pool size* is the number of servers actually working; it fell from 20 to 8, so each survivor carried 2.5× its normal share and also began to fail: a *cascade failure* (defined in "Why This Matters").

**Root cause** — The deepest underlying reason for a failure, not the visible symptom.

**JVM, heap, `-Xmx`** — The *JVM (Java Virtual Machine)* is the program that runs Java applications. The *heap* is the region of memory where Java objects live. `-Xmx8G` is a startup flag setting the maximum heap to 8 gigabytes (GB; one GB is about a billion bytes); `-Xmx24G` raises it to 24 GB. A larger heap generally means GC runs less often (though each run can take longer if it is not tuned).

**CMS vs G1GC** — Two *garbage collector* algorithms in Java. *CMS (Concurrent Mark-Sweep)* is an old one (removed from newer Java versions). *G1 (Garbage-First)* splits memory into regions and aims for short, predictable pauses; it is the default in modern Java.

**Passive outlier detection** — Removing servers based on how real traffic behaves instead of synthetic pings. *(Explained in "Health Checking" above.)*

**Circuit breaker on pool reduction** — A rule "if the pool has fallen below 50%, stop removing more servers", so the balancer never starves the survivors. *(Circuit breaker: "API Gateway" above.)*

**Liveness vs readiness** — Liveness: process alive? Readiness: ready for traffic? Here `/healthz` is made very forgiving (fails only if deadlocked, i.e. permanently stuck) while `/readyz` may fail during GC so traffic pauses without a restart. *(Both defined in "Health Checking" above.)*

**Immediate vs long-term fix** — Quick changes that stop the bleeding now, versus structural improvements later.

</details>

**Date:** October 2022 (composite of documented incidents).  
**Company:** E-commerce platform, 200 million users.

**What Happened:**

The platform's product service was under elevated load during a sale. One of 20 backend pods was experiencing intermittent GC pauses (300-600ms pause, every 2-3 minutes). During GC pauses, the pod's /healthz endpoint responded slowly (500ms) — exceeding the ALB's health check timeout of 200ms.

The ALB configured with `healthy_threshold=2, unhealthy_threshold=2, interval=5s`:
- At T+0: Pod GC pause begins. /healthz times out. Health check FAIL (1st).
- At T+5: GC pause ends. /healthz responds 10ms. Health check PASS. Resets fail counter.
- At T+7: Next GC pause. /healthz timeout. FAIL (1st again).
- Pattern: Pod constantly oscillates between HEALTHY and UNHEALTHY.

Because the pod was constantly flapping, the ALB was continuously draining and re-adding connections to this pod. During each drain cycle, ~500 in-flight requests were dropped. This happened every 2-3 minutes.

Meanwhile, each drain event caused the remaining 19 pods to receive a surge of the flapping pod's traffic. Those pods began experiencing elevated latency. Their health checks started failing. 3 more pods began flapping. The cascade reduced effective pool size from 20 to 8 pods, overloading those 8, causing further health check failures.

**Root Cause:**

1. Health check timeout (200ms) was too tight — GC pause longer than timeout
2. `unhealthy_threshold=2` too low — transient GC pause treated as failure
3. No GC tuning (JVM heap sized too small, frequent GC cycles)
4. No circuit breaker preventing cascade on pool reduction

**Fix Applied:**

```
Immediate:
  - ALB: increase health check timeout to 2000ms (2s)
  - ALB: increase unhealthy_threshold to 3 (3 consecutive failures required)
  - ALB: increase interval to 10s (reduces flapping sensitivity)
  - JVM: -Xmx8G → -Xmx24G (reduce GC frequency by 3x)
  
Long-term:
  - Migrate from CMS GC to G1GC (shorter, more predictable pauses)
  - Add passive outlier detection in Envoy (remove pods based on real traffic, not synthetic pings)
  - Add circuit breaker: if pool size drops below 50%, stop draining any more pods
  - Separate liveness (/healthz) from readiness (/readyz):
    /healthz: pass unless process is deadlocked (very permissive)
    /readyz: fail during GC pause if desired (remove from LB, don't kill pod)
```

---

### Scenario 2: Missing Connection Drain Causing Deployment Error Spike

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Deployment error spike** — A short burst of errors caused by releasing a new version. *(Deployment: "Learning Objectives" above.)*

**SaaS company** — A firm selling software as an online service. *(SaaS: "Reverse Proxy vs API Gateway" above.)*

**502** — HTTP status "Bad Gateway": the proxy could not get a valid answer from the server behind it.

**SIGTERM, TCP RST** — The "please shut down" signal and the connection-killing packet. Here the pod exited within 100 ms of SIGTERM, but the ALB kept sending requests to its address for ~5 s because it only learned of the removal at the next health check. Those requests hit a dead address and got a reset → 502. *(Both: "Connection Draining" above.)*

**Error-rate arithmetic** — 10% errors during 2-minute deployments × 8 deployments a day = 8 × 2 = 16 minutes of degraded service per day.

**Kubernetes YAML** — `terminationGracePeriodSeconds: 60` total time allowed; `lifecycle.preStop.exec.command: ["sleep","15"]` — a command written as a list: the program `sleep` with the argument `15`, i.e. wait 15 s *before* SIGTERM so the load balancer has time to stop routing there. The comments explain 15 s is longer than the typical propagation delay (~10–15 s), leaving 45 s (60 − 15) for in-flight requests. *(`preStop`: "Connection Draining" above.)*

**Go snippet** — `signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)` subscribes to shutdown signals; `<-quit` waits for one; `context.WithTimeout(..., 45*time.Second)` sets a 45 s deadline; `defer cancel()` cleans up; `server.Shutdown(ctx)` stops accepting new connections and waits for existing ones. *(All defined in "Connection Draining" above.)*

**Result: zero 502 errors** — The fix works because the pod stays alive and serving while the rest of the system learns it is leaving.

</details>

**Date:** Ongoing at many companies until they learn this lesson.  
**Company:** Mid-size SaaS company.

**What Happened:**

Every deployment caused a 2-minute window where ~10% of requests returned 502. Users noticed. Engineers thought it was a "deployment bug" in their application.

Root cause: Kubernetes terminated pods immediately on `SIGTERM`. The pod exited within 100ms. The ALB had a 5-second health check interval. During those 5 seconds, the ALB continued routing to the terminated pod's IP. Those requests received TCP RST → 502 errors.

10% error rate during 2-minute deployments × 8 deployments/day = 16 minutes of degraded service daily.

**Fix:**

```yaml
# kubernetes/deployment.yaml
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: api-server
          lifecycle:
            preStop:
              exec:
                command: ["sleep", "15"]
          # 15s sleep > ALB health check deregistration propagation (~10-15s)
          # App has 45s (60 - 15) to finish in-flight requests
```

```go
// app/main.go: graceful shutdown
signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
<-quit

ctx, cancel := context.WithTimeout(context.Background(), 45*time.Second)
defer cancel()
server.Shutdown(ctx)  // Stops accepting new connections, drains in-flight
```

Result: Zero 502 errors during subsequent deployments.

---

## Performance Considerations

### Load Balancer Throughput Benchmarks (2024)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Benchmark** — A standard measurement of how fast something is, so options can be compared.

**Throughput** — Work done per second. **RPS** = requests per second; **flows/s** = new connections per second; **K** = thousand, **M** = million. "2M RPS" = two million requests every second. *(Throughput, RPS: "L4 vs L7" above.)*

**Latency added** — The extra delay that one component adds to each request, in milliseconds (**ms**, a thousandth of a second).

**32 cores** — A *core* is one independent processing unit inside a CPU chip; 32 cores can work on 32 things at once. A bigger machine handles more traffic.

**Per node / per instance / horizontally** — *Per node* = for one machine. *Scale horizontally* = handle more load by adding more machines (instead of making one machine bigger, which is *vertical* scaling). Managed services such as ALB/NLB do this automatically, so one headline number is only per instance.

**Components named:** *AWS NLB (L4), AWS ALB (L7), HAProxy, Nginx, Kong, Istio Envoy sidecar, Cloudflare Workers* (all defined in earlier sections). *Per hop* = each extra step a request passes through adds this delay. *Cold start* = start-up delay of a program that is not warm.

**Typical production workloads vs micro-benchmarks** — A *micro-benchmark* measures one tiny operation in ideal lab conditions and usually looks much better than real life. The table's numbers are for realistic traffic.

**Table borders `──`** — Just drawn lines to organise the columns.

</details>

```
Component                  Throughput              Latency Added
──────────────────────────────────────────────────────────────────────
AWS NLB (L4)               millions of flows/s     <1ms
AWS ALB (L7)               1M RPS (across nodes)   1-3ms per request
HAProxy (L7, 32 cores)     2M RPS                  <1ms
Nginx (L7, 32 cores)       500K RPS                1-2ms
Kong (API GW, per node)    50K RPS                 3-10ms (with JWT)
Istio Envoy sidecar        50K RPS                 <1ms (per hop)
Cloudflare Workers         100K RPS per PoP        <5ms cold start
──────────────────────────────────────────────────────────────────────
All numbers: typical production workloads, not micro-benchmarks.
ALB/NLB scale horizontally — single numbers are per-instance.
```

### Connection Pool Sizing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Connection pool** — A set of already-open connections kept ready for reuse, so that a request does not pay the cost of opening a new connection. *(Connection pooling: "Visual Explanation" above.)*

**Keepalive / persistent connection** — Keeping a connection open after a request finishes so the next request reuses it, instead of closing it. Without it every request needs a new TCP connection plus a TLS handshake (about 3 round trips in the text's accounting), which is slow.

**Connection overhead arithmetic** — "100 RPS × 50 ms × 3 RTT = 15,000 ms of connection overhead" is a rough illustration of how much total waiting per second new connections would add (*RTT* = round-trip time; *overhead* = extra, non-useful work). *(The multiplication is a simplified illustration, not a precise model.)* With keepalive, 100 connections each completing 1000 ms ÷ 50 ms = 20 requests per second serve 100 × 20 = 2,000 RPS.

**Nginx keepalive directives** — `keepalive 64;` max idle persistent connections kept per *worker* (an Nginx process handling traffic); `keepalive_requests 10000;` close a connection after 10,000 requests; `keepalive_timeout 60s;` close idle connections after 60 s. `upstream backend_pool { server backend1:8080; ... }` defines the pool.

**Sizing rule: connections = max RPS × average response time (in seconds)** — This is Little's Law (*L = λ × W*, explained in "Netflix Zuul2" above). At 1000 RPS and 0.05 s average, you need 1000 × 0.05 = 50 connections in use at once. "Nearest power of 2 above 50" = 64 (powers of 2: 2, 4, 8, 16, 32, 64, …), a conventional round number with headroom.

</details>

```
Without keepalive (new connection per request):
  100 RPS × 50ms backend latency × 3 TCP+TLS RTT = 15,000 ms of connection overhead
  Effective RPS: limited by connection setup rate, not backend throughput
  
With keepalive (persistent connections):
  100 connections handle 100 RPS × (1000ms / 50ms) = 2000 RPS
  Connection setup overhead: 0 (reused connections)
  
Nginx keepalive configuration:
  upstream backend_pool {
      server backend1:8080;
      keepalive 64;       # Max idle persistent connections per worker
      keepalive_requests 10000;  # Max requests per connection before close
      keepalive_timeout 60s;     # Close idle connections after 60s
  }
  
Rule: keepalive connections = max_RPS × avg_response_time_seconds
      At 1000 RPS, 50ms avg: 1000 × 0.05 = 50 connections needed
      Set keepalive = 64 (nearest power of 2 above 50)
```

### HTTP/2 Multiplexing Benefits

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HTTP/1.1, HTTP/2, HTTP/3** — Three generations of the web protocol. *(Defined in "Prerequisites" above.)*

**Pipelining** — Sending several requests down one connection without waiting for each answer. HTTP/1.1 has it in theory but browsers essentially never enabled it because it works badly. **Without pipelining**: request, wait, request, wait… Browsers therefore open about **6 connections** per site to fetch several things in parallel.

**Head-of-line blocking** — When one slow item at the front of a queue holds up everything behind it, like a slow customer at a till. In HTTP/1.1, a slow response on a connection blocks later responses on that connection. HTTP/2 removes this at the HTTP level; but it still exists at the TCP level, because a single lost packet stalls the whole TCP connection until re-sent.

**Streams / multiplexing** — HTTP/2 carries many independent *streams* (each a request/response pair) interleaved over one connection. *(Multiplexing: "Visual Explanation" above.)*

**Server push** — An HTTP/2 feature where the server sends files it expects the browser will need (CSS, JS) before they are asked for. *Note:* in practice this feature has been removed from major browsers and is rarely used today.

**HPACK (header compression)** — Headers repeat a lot (same cookies, same browser name) so HTTP/2 compresses them; the text says 60–80% smaller.

**HTTP/3 and QUIC** — HTTP/3 runs on **QUIC**, a protocol built on UDP. Each QUIC stream is independent, so a lost packet only delays its own stream: no TCP head-of-line blocking. **0-RTT** lets a returning client send data in the very first message (no waiting). **Connection migration** lets a connection survive a network change (Wi-Fi → 4G), because it is identified by an ID rather than by IP addresses.

**p99 latency; lossy networks** — *p99* = the speed 99% of requests beat (the slowest 1% are worse). A *lossy* network drops many packets (typical for mobile signals), so QUIC's independence helps. "10–30% reduction" is the text's estimate. *(p99: "Load Balancing Algorithms" above.)*

**Mobile users** — Users on phones, whose connections change and have more packet loss.

</details>

```
HTTP/1.1 without pipelining:
  Request 1 → wait for response → Request 2 → wait → Request 3 ...
  6 connections per browser, sequential within each

HTTP/1.1 with keepalive:
  6 parallel requests, but each connection is head-of-line blocked
  
HTTP/2:
  Single connection, multiple streams (requests/responses) interleaved
  No head-of-line blocking at HTTP layer (still exists at TCP layer)
  Server push: backend can proactively send CSS/JS before browser asks
  Header compression (HPACK): reduces header size by 60-80%
  
HTTP/3 (QUIC):
  No TCP head-of-line blocking (independent QUIC streams)
  Faster connection establishment: 0-RTT for previously seen hosts
  Connection migration: works across network changes (WiFi → 4G)
  
  For mobile users: HTTP/3 reduces p99 latency by 10-30% in lossy networks
```

---

## Trade-offs

### Load Balancing Algorithm Selection

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off table** — A comparison table showing, for each choice, where it shines and where it hurts. *(Trade-off: "Learning Objectives" above.)*

**Round robin** — Take turns across servers. Best when all requests cost about the same and servers are alike; weak when requests differ or servers slow down. **Weighted round robin** — round robin with different shares per server; static weights cannot react to slowdowns. **Least connections** — send to the server with fewest open connections; good for long, variable-length connections but unstable for very short requests, since the counts flicker. **EWMA / Peak EWMA** — pick by recent response time × load; adapts to slow servers but is more complex. **Consistent hash** — same key to same server; gives *session affinity* (a user sticks to one server) and *cache locality* (a server keeps the same users' data in its cache), but *uneven key distribution* ("hot keys") overloads one server. *(All five algorithms explained in "Load Balancing Algorithms" above.)*

**Stateless / state required** — *Stateless* means nothing remembered between requests. *State required* is the data the balancer must store: none, static configuration, a counter per server, an average per server, or a hash ring.

**Heterogeneous hardware / dynamic capacity** — A mix of machine sizes; capacity that changes over time (a server temporarily slow).

**Workload** — The kind and mix of requests being served.

</details>

| Algorithm | Best For | Worst For | State Required |
|---|---|---|---|
| Round Robin | Uniform workloads, stateless | Mixed request costs, variable backend speed | None |
| Weighted RR | Heterogeneous hardware | Dynamic capacity changes | Static config |
| Least Connections | Long-lived connections, variable durations | Short requests (connection count unstable) | Per-backend counter |
| EWMA / Peak EWMA | Mixed workloads, GC-prone backends | Simple setups (complexity overhead) | Per-backend EWMA |
| Consistent Hash | Session affinity, cache locality | Uneven key distribution (hot keys) | Hash ring |

### API Gateway Product Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Product comparison** — A table comparing real gateway products on speed, delay, how they are run, and what each is best at.

**Throughput** — Requests per second (RPS) a node can handle. "50K+ RPS" = over 50,000. **Latency** — extra delay per request (ms).

**Deployment: self-hosted vs managed vs hybrid** — *Self-hosted* = you install and operate it on your own servers (more control, more work). *Managed* = a cloud company operates it for you (less work, less control, usage-based price). *Hybrid* = a mix: for example the control panel in the vendor's cloud with traffic handled in your data center.

**Open source (OSS)** — Software whose code is public and free to use.

**Kong (OSS), AWS API Gateway, Apigee, Envoy (custom), Nginx + Lua, Traefik** — The six products. *Kong* has a big *plugin ecosystem* (many add-ons) and is *Kubernetes-native* (it integrates directly with Kubernetes). *AWS API Gateway* integrates deeply with Amazon services, and "zero ops" means no servers for you to run. *Apigee* is enterprise-focused with strong analytics. *Envoy* is the fastest but most complex to configure. *Nginx + Lua* uses **Lua**, a small, fast scripting language, to add custom logic into Nginx. *Traefik* auto-discovers services in container platforms. *(All introduced in earlier sections.)*

**"Unlimited (managed)"** — The cloud provider scales it for you (within account quotas).

</details>

| Product | Throughput | Latency | Deployment | Key Strength |
|---|---|---|---|---|
| Kong (OSS) | 50K+ RPS | 3-10ms | Self-hosted | Plugin ecosystem, Kubernetes native |
| AWS API Gateway | Unlimited (managed) | 5-20ms | Managed | AWS integration, zero ops |
| Apigee | 50K+ RPS | 5-15ms | Managed/hybrid | Enterprise, analytics |
| Envoy (custom) | 100K+ RPS | <1ms | Self-hosted | Maximum performance, highest complexity |
| Nginx + Lua | 200K+ RPS | 1-3ms | Self-hosted | Performance, simplicity for small teams |
| Traefik | 50K+ RPS | 2-5ms | Self-hosted | Kubernetes-native, auto-discovery |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production** — The live system real users depend on (as opposed to a practice copy used for testing). "Production considerations" = lessons about running things for real, where mistakes cost users.

**Liveness probe vs readiness probe** — A *probe* is Kubernetes' name for a health check. *Liveness* asks "is it alive?" and a failure causes a **restart** (expensive: the pod loses its memory and warm caches, and takes time to start). *Readiness* asks "can it take traffic right now?" and a failure only removes it from the load balancer (cheap, instant, reversible). Use different URLs for each. *(Fully explained in "Health Checking" above.)*

**Connection draining / `deregistration delay` / `preStop` sleep** — Letting in-flight requests finish before a server leaves. *Deregistration delay* is the ALB's wait time (set to 30–60 s here). A `preStop` *hook* is a command Kubernetes runs just before stopping a container; `sleep` there gives time for the removal to *propagate* (spread) to every balancer. *(Explained fully in "Connection Draining" above.)*

**p99 latency; timeout set to 3× p99** — *p99* = the time that 99% of requests beat. If p99 is 500 ms, the health check's timeout (the longest it waits) should be about 1,500 ms, so ordinary slow requests do not look like failures. `unhealthy_threshold=3` = three failed checks in a row are needed to remove a server. *(Defined above.)*

**HTTP/2 end-to-end; gRPC; h2c; multiplexing; header compression** — *HTTP/2* lets many requests share a connection (*multiplexing*) and compresses headers. People often use it only between the user and the load balancer, and drop back to HTTP/1.1 behind it, losing those benefits. **gRPC** is a fast service-to-service protocol that requires HTTP/2. **h2c** means "HTTP/2 over cleartext": HTTP/2 without TLS encryption, commonly used on trusted internal links. *Upstream* means "towards the backend". *(HTTP/2: "HTTP/2 Multiplexing Benefits" above.)*

**Circuit breaker at the gateway; 503** — Stopping calls to a down service. When the circuit is open the gateway immediately returns **503 Service Unavailable** ("try later") instead of forwarding. Without it requests pile up and use up the gateway's *connection pool slots* (the limited number of connections it may hold), harming other services too. *(Circuit breaker: "API Gateway" above.)*

**Rate-limit scopes** — *Scope* = what the counter is attached to. **Per-IP** — one network address (stops floods from one source but not abuse by a logged-in user). **Per-user** — one account. **Per-tenant** — one customer organisation, so one customer cannot starve the others. **Per-endpoint** — one URL, to protect expensive operations. **Credential stuffing** — an attack where criminals try millions of stolen username/password pairs on a login page; it comes from many IPs, so per-IP limits alone do not stop it. Use **independent counters** (each scope counted separately). *(Rate limiting: "Prerequisites" above; **DDoS**: "Visual Explanation".)*

**Anycast / global load balancer / multi-region active-active** — *(Anycast: "Global Load Balancing" above.)* **Multi-region active-active** means complete copies of your application run in several regions at once and *all* serve users (as opposed to *active-passive*, where a standby region sits idle until a disaster). **UX** = user experience, how using the product feels.

**Cloudflare, AWS Global Accelerator** — Global edge services. *(Explained above.)* "<50 ms globally" means nearly every user is under 50 ms from an edge.

**Load balancer access log vs application log** — A *log* is a time-ordered text record of events. The balancer writes its own *access log* of every request it handled; the application writes its own log. Errors such as `502`/`503` created *by the balancer* ("connection refused" means the target refused the connection; "timeout to backend" means no answer in time) never reach the application, so they appear only in the balancer's log. Set alerts on both.

**Per-node counters vs distributed counters** — If each gateway copy counts alone, 100 attackers each sending 1 request to 100 different copies stay under every local limit while exceeding the global limit. *Distributed* storage (Redis, or **DynamoDB**, Amazon's managed database) shares one count among all copies. *(Redis: "Health Checking" above.)*

**WAF, managed rule group, ModSecurity, false positive, count mode, block mode** — A *WAF (Web Application Firewall)* filters attack-like requests. **AWS WAF** is Amazon's; a *managed rule group* is a ready-made rule set maintained by a vendor. **ModSecurity** is a well-known open-source WAF engine. A *false positive* is a harmless request wrongly blocked (JSON bodies, **base64**-encoded data — binary data turned into plain text characters — or unusual headers often look like attacks). *Count mode* only records what it would block; *block mode* really blocks. Running count mode first (2 weeks) lets you tune before blocking. *(WAF: "Global Load Balancing" above.)*

**Tuning** — Adjusting settings based on real observations until they work well. **Rule exceptions** — permitted patterns the WAF should ignore.

</details>

1. **Separate liveness and readiness probes.** Liveness failing restarts the pod (expensive). Readiness failing removes it from the load balancer (cheap and fast). A pod with a slow database connection should fail readiness (stop receiving traffic) without being restarted. Configure both probes with different endpoints and different semantics.

2. **Always configure connection draining.** Every load balancer that terminates connections before backends finish draining causes errors during deployments. Set ALB deregistration delay to 30-60 seconds. Configure `preStop` sleep hooks in Kubernetes to match propagation latency (typically 5-15 seconds).

3. **Set health check timeouts higher than p99 latency.** If your backend's p99 is 500ms and your health check timeout is 200ms, your health check will fail during normal elevated latency, causing flapping. Set timeout to 3× p99 latency. Use `unhealthy_threshold=3` to require 3 consecutive failures before removal.

4. **Enable HTTP/2 end-to-end.** HTTP/2 between client and load balancer is widely done. HTTP/2 between load balancer and backend (gRPC or h2c) is frequently missed — many teams downgrade to HTTP/1.1 internally, losing multiplexing and header compression. Verify your nginx/envoy configuration explicitly enables HTTP/2 upstream.

5. **Implement circuit breakers at the gateway, not just in application code.** If a backend service goes down, the API gateway's circuit breaker should open immediately and return 503 without forwarding requests. Without a gateway-level circuit breaker, thousands of requests queue up against the unavailable backend, consuming gateway connection pool slots and cascading to other services.

6. **Rate limit at multiple scopes.** Per-IP rate limiting stops DDoS but not authenticated abuse. Per-user rate limiting stops individual abusers but not credential stuffing. Per-tenant rate limiting prevents one tenant from starving others. Per-endpoint rate limiting protects expensive endpoints. Implement all four with independent counters.

7. **Use Anycast or global load balancers for latency-critical services.** For services that must be fast globally (login, checkout, real-time APIs), the ~300ms round-trip penalty of routing all traffic to a single region is a significant UX degradation. Cloudflare, AWS Global Accelerator, or multi-region active-active reduces this to <50ms globally.

8. **Monitor the load balancer's error log, not just application logs.** 502/503 errors generated by the load balancer (connection refused, timeout to backend) appear in the LB access log, not in the application log. Set up separate alerts for LB-level error rates in addition to application-level error rates.

9. **Test your rate limiter under distributed attack patterns.** Rate limiters with per-node counters (not distributed Redis/DynamoDB) fail against distributed attacks: 100 attackers each sending 1 request to 100 different application instances bypass per-node limits but exceed global limits. Always use distributed rate limit storage for public APIs.

10. **WAF rules require tuning, not just activation.** Enabling AWS WAF's managed rule group or ModSecurity with default rules frequently produces false positives (blocking legitimate requests) on API endpoints with complex JSON bodies, base64-encoded data, or unusual headers. Run in "count" mode for 2 weeks before "block" mode. Tune rule exceptions for known-good patterns.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Sticky sessions / cookie-based affinity** — Always routing one user to the same server, usually by a *cookie* (a small piece of text a browser stores and sends with every request; here it names the server to use). It exists because the server keeps that user's *session state* (login, cart) in its own memory. *(Sticky sessions: "Load Balancing Algorithms" above.)*

**Externalizing state; stateless backends; Redis** — Moving the remembered data out of each server into a shared store (such as **Redis**, a very fast shared memory database) so any server can serve any user. Servers that keep no private memory between requests are *stateless*. Benefits: easy *horizontal scaling* (adding more servers to share load), and no lost sessions when one restarts. *(Redis: "Health Checking" above.)*

**Pod restart** — Kubernetes replacing a container; anything stored only in its memory disappears.

**Health check interval vs timeout** — The *interval* is how often a check runs; the *timeout* is how long each check waits for an answer. If both are 5 s, a slow response runs straight into the next check with zero gap, so brief slowness snowballs into continuous failures. Rule of thumb: timeout ≤ 50% of interval (e.g. interval 10 s, timeout 3 s). *(Health checks: above.)*

**Connection pool limit / `proxy_max_connections`** — A cap on how many connections the gateway opens to a backend. A backend that can handle 100 connections will crash if 10,000 arrive, so set the cap below its maximum. *Note:* the exact setting name varies by software; in Nginx the per-server limit is called `max_conns` inside the `upstream` block (`proxy_max_connections` as written is not a standard Nginx directive).

**Load balancer IP addresses; DNS name** — Cloud balancers such as **AWS ALB** are made of many machines that appear, disappear, and change IPs as traffic grows. Therefore always connect using the balancer's *DNS name* (which always points to the current IPs), never a copy of its IPs. *(DNS: "Prerequisites" above.)*

</details>

1. **Using sticky sessions (cookie-based affinity) instead of externalizing state.** Routing all requests from a user to the same backend because session state is stored in process memory. This makes horizontal scaling impossible and causes all sessions to drop when a pod restarts. Externalize session state to Redis; make backends truly stateless.

2. **Setting health check interval equal to health check timeout.** If the interval is 5s and timeout is 5s, the load balancer has zero time between checks. Any brief slowness cascades into continuous check failures. Timeout should be at most 50% of interval. Typical: interval=10s, timeout=3s.

3. **Not setting maximum connection pool size on the API gateway.** An API gateway without a connection pool limit will open unlimited connections to a backend under high load. A backend with a 100-connection limit will see 10,000 connection attempts and crash. Always set `proxy_max_connections` or equivalent — a limit below the backend's maximum.

4. **Treating the load balancer's IP as stable.** AWS ALB IP addresses change without notice (load balancers scale horizontally). Services that directly connect to ALB IP addresses (instead of DNS names) break when IPs rotate. Always use the ALB DNS name, never its IP addresses.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**JWT validation per microservice** — Each small service verifying logins itself means duplicated code (with possible subtle bugs), repeated downloads of the public-key list (**JWKS endpoint**: a URL publishing the keys, which adds delay), and inconsistent behaviour on bad tokens. Do it once at the gateway, which forwards *identity headers* (trusted info like `X-User-ID`). *(JWT, JWKS, microservice: explained in "API Gateway" and "Why This Matters" above.)*

**Health check load arithmetic** — 100 backends × 10 checks per second = 1,000 extra test requests per second. At large scale this *synthetic* traffic matters, so make `/healthz` extremely cheap: no database calls, and exclude it from business request-rate metrics (a *metric* is a measured number tracked over time, such as requests per second).

**Synchronous vs asynchronous health checks** — *Synchronous* = do the check as part of handling each user request (the user waits). *Asynchronous* = run in the background on a timer and just update a list; user requests look at the list. Asynchronous is correct: it adds no per-request delay.

**Staging environment; SIGTERM handler; preStop timing; in-flight duration** — *Staging* is a copy of production used for rehearsal. A *SIGTERM handler* is application code that reacts to the "please shut down" signal by draining. All these interact (balancer vendor, drain timeout, handler, hook timing, how long requests last), so rehearse a pod termination under load there and watch the error rate. *(All explained in "Connection Draining" above.)*

**Load balancer vendor** — The company/product providing the balancer (AWS, Google, Nginx…); behaviours differ.

</details>

1. **Implementing JWT validation in every microservice instead of at the gateway.** Each service writes its own JWT validation code (often with subtle bugs), makes its own JWKS endpoint calls (adds latency), and fails differently on invalid tokens. Centralize validation at the API gateway; propagate identity headers that services trust.

2. **Not accounting for health check load at scale.** 100 backends × 10 health checks/second = 1000 synthetic requests/second to backend /healthz endpoints. At scale, health check traffic becomes non-trivial. Design /healthz to be extremely cheap (no DB calls) and don't count it in backend request rate metrics.

3. **Configuring synchronous health checks but asynchronous backend pool updates.** Some architectures check health synchronously per request (adds latency) rather than asynchronously (background). Asynchronous health checks are correct: the pool is always updated in the background; individual requests don't wait for health checks. If you're adding health check latency per request, you've implemented this incorrectly.

4. **Not testing connection draining in staging before production.** Connection draining behavior depends on: load balancer vendor, drain timeout configuration, application SIGTERM handler, Kubernetes preStop hook timing, and in-flight request duration. These interact in non-obvious ways. Simulate a pod termination under load in staging and observe the error rate before deploying to production.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design (like a bad smell in a kitchen) that suggests deeper trouble, even though nothing has visibly broken yet.

**Business logic** — Code that encodes the rules of *your particular business* (how discounts work, who may approve a refund), as opposed to generic plumbing (routing, security). If the gateway grows business rules, it has quietly become a service of its own, hard to test and deploy, and a risky single point of failure. Business logic belongs in services. *(API gateway: title section above.)*

**Public endpoint** — A URL that anyone on the Internet can call. Without rate limiting, even a harmless one such as `GET /healthz` can be hammered millions of times a second in a **DDoS** attack (a flood of fake traffic from many machines). *(Rate limiting, DDoS: above.)*

**Single-region load balancer for a global service** — Everything enters through one geographic region, so distant users suffer 100–300 ms of travel delay before your code even starts. Cheapest big latency win: add edge/global routing. *(Region, latency: above.)*

**Health check endpoint calling external dependencies** — If `/healthz` queries the database, Redis, and an external API, each check adds load and latency to them, and any slow dependency makes the check fail, so healthy servers get removed exactly when you need them most. *(Dependencies: "Health Checking" above.)*

**Keepalive disabled between load balancer and backends** — Persistent connections off, so each request pays a new TCP + TLS set-up (10–50 ms). In Nginx, add `keepalive N` to the `upstream` block. *(Keepalive: "Connection Pool Sizing" above.)*

</details>

- **API gateway doing business logic:** If your API gateway contains conditional routing based on user-specific data (beyond simple headers), it's become a service. Business logic belongs in services, not infrastructure.
- **No rate limiting on public endpoints:** Every public API endpoint without rate limiting is an open invitation to accidental or deliberate overload. Even endpoints that seem harmless (GET /healthz) can be called millions of times/second in a DDoS.
- **Single-region load balancer for a global service:** If your users are global but all traffic routes to one region's LB, users in distant regions experience 100-300ms of unnecessary latency before their request even reaches your application. This is the most common and most impactful latency source to fix.
- **Health check endpoint calling external dependencies:** A /healthz endpoint that makes a database query, Redis call, and external API call to determine health introduces latency, adds load to those dependencies, and fails the health check when any dependency is slow — causing unnecessary pod removals during dependency slowdowns.
- **Keepalive disabled between load balancer and backends:** This is the most common performance mistake in Nginx configurations. Every request creates a new TCP+TLS connection to the backend, adding 10-50ms of connection setup overhead. Always configure `keepalive N` in upstream blocks.

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal engineer** — One of the most senior engineering roles: someone who makes company-wide technical decisions and thinks several years ahead, balancing technology against business reality.

**Perspective** — A way of looking at the topic. Each paragraph in this section is a bold claim followed by its reasoning.

**Edge as a product layer** — Users never see your database; they *do* feel the edge's speed and errors on every single request. So it deserves the same design care as any core component. *(Edge, latency: above.)*

**Rate limiting and threat model** — A *threat model* is a written answer to "who might attack or abuse us, and how?" Rate limits only make sense against it. An API for a few enterprise customers using **API keys** (secret identifiers for known apps) needs different limits than a public API for anonymous users. *Instrumented* limits means you measure real traffic and adjust them.

**Heroku** — A platform that hosts apps for you without you running servers or load balancers (a *PaaS, Platform as a Service*). The point: no load balancer is correct for a tiny startup; the same setup would be wrong for a 500-engineer company. *Growth trajectory / 2× growth* = expected increase in traffic; the principal changes the architecture *before* the growth hits.

**Single Nginx instance** — One Nginx machine handling all traffic: a *single point of failure* (if it dies, everything dies) and a capacity ceiling.

**Adaptive concurrency limiting vs fixed rate limits** — Fixed limits are tuned for good days: too generous when servers struggle, too tight when they have spare room. Adaptive (gradient-based) limits measure latency and adjust. *(Explained fully in "Netflix Zuul2" above.)* Companies named (Netflix, Uber, Google, Amazon) are large Internet firms that use the technique.

**Global edge as baseline** — "Edge" = servers near users. A *CDN*, *Anycast*, or *multi-region active-active* (all defined above) is the minimum for a product with global users. *Structurally slower* means slowness built into the design that no tuning can fix, because of the speed of light. Pricing examples: Cloudflare Free/Pro are low-cost plan tiers; the "$0.01/GB" is an approximate data-transfer price (the actual AWS Global Accelerator bill also has an hourly fee, so treat it as illustrative).

**Cost vs latency benefit** — Comparing what you pay with the time saved for every user.

</details>

**The edge is not "just infrastructure" — it is the first and most visible layer of your product.**  
A 200ms latency reduction at the edge is visible to every user on every request. A 502 error from a misconfigured health check during a deployment is user-facing. The edge layer deserves the same architectural attention as your database design or service decomposition.

**Rate limiting strategy reflects your product's threat model.**  
The question "what should my rate limits be?" cannot be answered without answering "what threats am I protecting against, and who are my users?" An API that serves only enterprise customers via API keys needs different rate limiting than a consumer API serving anonymous users. Rate limits that are too tight break legitimate use cases; too loose, they offer no protection. The right answer is instrumented limits that you tune based on observed traffic patterns.

**The canonical "correct" edge architecture is a function of team size and traffic volume.**  
A three-person startup running on Heroku with no load balancer is not "doing it wrong" — they are making the correct decision for their scale. A 500-engineer company running all traffic through a single Nginx instance is doing it wrong because they've outgrown the model. The principal engineer recognizes the current scale, the next 2x growth trajectory, and the architectural changes needed before that growth happens — not after.

**Adaptive concurrency limiting (gradient-based) is strictly superior to fixed rate limits for protecting backends.**  
Fixed rate limits are calibrated for normal operating conditions. They over-allow during backend degradation (causing cascade failures) and under-allow during spare capacity (wasting resources). Gradient-based limits automatically track backend health and adjust. Netflix, Uber, Google, and Amazon all use adaptive concurrency limiting internally. The complexity cost of implementing it is worth it for any service with variable backend performance characteristics (which is all of them at scale).

**Global edge is not a luxury — it is the baseline for global products.**  
If your product serves users in multiple continents and you have a single regional origin without any edge presence, you are delivering a product that is structurally slower for 70%+ of your users compared to what's technically achievable. CDN, Anycast, or multi-region active-active is not a scaling optimization for "later" — it's the minimum viable architecture for a global product. The cost is lower than most teams assume (Cloudflare Free/Pro, AWS Global Accelerator starts at $0.01/GB), while the latency benefit is immediate and universal.

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or exercise where engineers examine a design and ask "what could go wrong?" The questions below are practice for that. You do not need to answer them to continue; just make sure each term makes sense.

**Q1 vocabulary** — *p99* = 99th-percentile latency; *health check timeout* = how long the balancer waits for a reply (500 ms); *interval* = time between checks (5 s); *partial GC pause* = a freeze of part of a program's work while memory is cleaned; "the balancer's view of the pool" = which servers it currently believes are healthy. The question: with p99 = 300 ms, timeout = 500 ms, then a spike to 800 ms for 2 minutes, checks time out, servers get removed, and the pool shrinks. *(All defined in "Health Checking" and "Why This Matters" above.)*

**Q2: gRPC, client-facing vs service-to-service** — *gRPC* is a fast protocol between services, built on HTTP/2. *Client-facing traffic* comes from users' devices; *service-to-service* (also called *east-west*) traffic is internal. Think about which balancing level (L4 or L7) fits each. *(L4/L7: "L4 vs L7" above.)*

**Q3: Identity provider, JWKS endpoint, 100K RPS** — An *identity provider* is the system that logs users in and issues tokens (examples: Okta, Auth0, Google). Calling its JWKS endpoint on every request at 100,000 requests/s would overload it and add delay; the usual answer is to cache the keys and verify signatures locally. *(JWT/JWKS: "API Gateway" above.)*

**Q4: Little's Law, queue depth** — *Queue depth* = how many requests are waiting. L = λ × W links latency, arrival rate and requests in the system. *(Explained fully in "Netflix Zuul2" above.)*

**Q5: Rolling deployment errors** — Replacing servers a few at a time; the question asks which *infrastructure-only* changes (draining, preStop, readiness) remove the errors without touching application code. *(Above.)*

**Q6: Anycast vs GeoDNS; failure modes; failover** — Two ways to steer users to the nearest region; compare how each behaves when a region dies (DNS caching delays GeoDNS; BGP reroutes Anycast quickly). *(Above.)*

**Q7: Five rate limiting scopes; multi-tenant** — Per-IP, per-user, per-tenant, per-endpoint, global (see "Production Considerations").

**Q8: TLS re-encryption** — Decrypt at the edge, then encrypt again to the backend. It protects internal traffic from eavesdroppers but means managing certificates at both places. *(TLS strategies: above.)*

**Q9: Bot traffic, legitimate users** — A **bot** is automated software (often malicious) pretending to be a user. The question asks how the edge can keep 50,000 real requests alive among 500,000 per second. Ideas include CDN absorption, WAF, bot detection, per-client limits and load shedding. *(Above.)*

**Q10: Kong vs AWS API Gateway; startup vs 200-engineer company; ARR; data residency** — *ARR* = yearly subscription revenue; *data residency* = legal rules requiring data to stay in a certain country or region, which can rule out some managed services. *(Self-hosted vs managed: "API Gateway Product Comparison" above.)*

</details>

1. A backend service's p99 latency under normal load is 300ms. The load balancer's health check timeout is currently 500ms and the interval is 5s. During a partial GC pause, latency spikes to 800ms for 2 minutes. Describe exactly what happens to the load balancer's view of the backend pool. What configuration changes prevent the health check from falsely detecting the backend as unhealthy?

2. Explain the difference between L4 and L7 load balancing. For a gRPC microservices architecture, which is appropriate for client-facing traffic? Which for service-to-service traffic within the cluster? Why?

3. An API gateway validates JWT tokens on every request by calling the identity provider's JWKS endpoint. Under high load (100K RPS), what problems does this create? How would you redesign the JWT validation to be both secure and performant?

4. Describe the mathematical relationship between backend latency, concurrency limit, and queue depth using Little's Law. How does the gradient-based concurrency limiter use this relationship to prevent cascade failures?

5. A service experiences a 10% error rate during every rolling deployment. Without changing the application code, what three infrastructure changes would eliminate or reduce these errors?

6. Compare Anycast and GeoDNS for global traffic routing. What are the failure modes of GeoDNS during a regional failure? Why does Anycast have faster failover?

7. A team is designing an API gateway for a multi-tenant SaaS platform. List five rate limiting scopes they should implement and explain why each scope is necessary independently of the others.

8. Explain TLS re-encryption (edge termination + re-encryption to backend). What security guarantee does it provide that edge-only termination does not? What operational complexity does it add?

9. A public API endpoint receives 500,000 RPS during a product launch, far exceeding the 50,000 RPS capacity of the API gateway. Only 50,000 of those requests are from legitimate users; the rest are bot traffic. How would you design the edge layer to protect the legitimate users while rejecting the bots?

10. Compare Kong (self-hosted API gateway) vs AWS API Gateway (managed). For a startup processing $10M ARR with a 5-engineer team, which would you recommend? For a 200-engineer company with strict data residency requirements? Justify both recommendations with specific trade-offs.

---

## Visual/Animation Specification

### Animation 1: Load Balancing Algorithm Comparison

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written design for a moving, interactive picture that would help teach a concept. Nobody has built it here; it describes what it should show. *Interactive* = the viewer clicks buttons and sees the result.

**Visualization / panel / node / dot** — A *visualization* is a picture of how data behaves. A *panel* is a region of the screen. A *node* is one box representing a server. A *dot* is one request flowing toward a server.

**Active connections, EWMA latency, health status** — The three live numbers on each server box: how many connections it has, its recent average response time, and whether it is healthy. *(All defined in "Load Balancing Algorithms" and "Health Checking" above.)*

**"Introduce GC Pause" / "Recover D"** — Buttons that simulate backend D freezing (latency jumps to 1000 ms) and then recovering. *(GC pause: "Why This Matters" above.)*

**Colours: red slow, green good** — A visual cue showing which requests go to slow vs healthy servers.

**What the demo shows** — Round robin keeps sending 25% of dots to D regardless. Least connections slowly sends fewer as D's open connections build up. EWMA reacts quickly because D's score (latency × load) jumps. Consistent hash is also shown for comparison.

**Quantitative panel; p99; error rate** — A numbers panel; *p99* = slowest-1% latency threshold; *error rate* = percentage of requests that fail. *(p99: "Load Balancing Algorithms" above.)*

</details>

Interactive side-by-side visualization of 4 backends:
- Left panel: Algorithm selector (Round Robin, Least Connections, EWMA, Consistent Hash)
- Center: 4 backend nodes shown as boxes with real-time metrics: active connections, EWMA latency, health status
- Request stream: animated dots flowing from left, each dot showing routing decision
- Backend D: click "Introduce GC Pause" → D's latency indicator jumps to 1000ms
- Watch: Round Robin still sends 25% of dots to D (colored red = slow)
         Least Connections: fewer dots to D as connections accumulate
         EWMA: dots rapidly avoid D (gradient drops), redistribute to A/B/C (colored green)
- "Recover D" button: D's latency returns to normal, watch EWMA gradually restore traffic
- Quantitative panel: p99 latency and error rate for each algorithm in real-time

### Animation 2: Connection Draining vs Abrupt Shutdown

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Timeline visualization** — A picture that shows events along a time axis, left to right.

**Rolling deployment** — Replacing servers a few at a time. *(Explained in "Learning Objectives" above.)* The text uses 10 pods rolled one after another.

**Abrupt shutdown vs connection draining** — *Abrupt*: the server is killed at once and its in-flight requests are lost (shown as red crosses/explosions). *Draining*: the balancer stops sending new traffic, existing requests finish, then the server exits (green checks). *(Both: "Connection Draining" above.)*

**Error rate counter** — A running percentage of failed requests; spikes of 10–30% without draining, a flat 0% with it.

**preStop sleep + graceful shutdown** — The two ingredients of draining: a short wait for the removal to spread, then the application finishing its work before exit. *(Above.)*

**TCP RST → 502 vs redirected → 200 OK** — Without draining, requests reaching the dead pod get a connection reset and the user sees 502; with draining, the balancer sends them to healthy pods and users get **200 OK** (the standard success status). *(RST, 502: "Connection Draining" above.)*

**Side-by-side** — Two views placed next to each other for comparison.

</details>

Timeline visualization showing a rolling deployment:
- Top timeline: without connection draining
  - Each pod termination shown as red explosion; in-flight requests shown as red X marks
  - Error rate counter spikes 10-30% during each termination
- Bottom timeline: with connection draining (preStop sleep + graceful shutdown)
  - Pod termination: green check; LB stops routing; existing requests complete normally
  - Error rate counter: flatline at 0% during deployment
- Side-by-side request flow during termination:
  Without drain: requests arriving at terminated pod → TCP RST → 502
  With drain: requests arriving → redirected to healthy pods by LB → 200 OK
- Clock showing total deployment time for 10-pod rolling update

---

## Hands-On Tutorial: Full Edge Stack with Docker Compose

### Step 1: Infrastructure Setup

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Hands-on tutorial** — A guided exercise where you build a small working version of what the chapter described, on your own computer. Do this only after the concepts make sense; a laptop can run the whole edge stack in miniature.

**Docker, image, container** — *Docker* is a tool that runs programs in *containers*: lightweight, isolated boxes that include everything the program needs, so it behaves the same on every computer. An *image* is the frozen template a container starts from (like a recipe or an installer). `nginx:1.25` = the Nginx program, version 1.25. `redis:7.2-alpine` = Redis 7.2 built on *Alpine*, a very small Linux, so the image is tiny.
- *Analogy:* a shipping container: the same box fits on any ship, truck, or train.

**Docker Compose and `docker-compose.yml`** — *Docker Compose* starts several containers together from one description file written in **YAML** (indentation-based settings; *(YAML: "Health Checking" above)*). Key names:
- `version: '3.8'` — the file-format version (newer Compose no longer needs this line).
- `services:` — the list of containers. Each has a name such as `nginx-lb`, `api-v1-1`, `api-v1-2`, `api-v2-canary`, `redis`. The comments after `#` explain their roles: the L7 load balancer, two *stable* v1 backends, one *canary* v2 backend that gets about 10% of traffic, and Redis for shared rate-limit counters.
- `image:` — which template to use.
- `ports: - "80:80"` — *port mapping* `host:container`: traffic arriving at port 80 of your computer is forwarded into port 80 of the container. Port 443 is HTTPS. `6379` is Redis' standard port.
- `volumes: - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro` — *mount* a file from your computer into the container: `host-path:container-path:options`; `:ro` means *read-only* (the container cannot change it). `./` means "relative to the current folder".
- `depends_on:` — start these containers first.
- `healthcheck:` — how Docker tests a container. `test: ["CMD","curl","-f","http://localhost/healthz"]` runs the program `curl` (a command-line tool for making web requests); `-f` makes it exit with an error on HTTP failures. `interval: 10s` (test every 10 seconds), `timeout: 3s` (give each test 3 s), `retries: 3` (3 failures in a row mark it unhealthy), `start_period: 5s` (ignore failures during the first 5 s while starting). `localhost` means "this same machine/container". *(Make sure `curl` exists in your backend image or the check will always fail.)*

**Canary** — The experimental new version (v2). **Stable** — the proven version (v1). *(Canary: "Visual Explanation" above.)*

**Redis for distributed rate limiting** — Redis stores the request counters in one shared place so all gateway copies count together. *(Rate limiting scopes and Redis: above.)*

</details>

```yaml
# docker-compose.yml
version: '3.8'

services:
  # L7 Load Balancer (Nginx)
  nginx-lb:
    image: nginx:1.25
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    depends_on:
      - api-v1-1
      - api-v1-2
      - api-v2-canary

  # Stable backends (v1)
  api-v1-1:
    image: nginx:1.25
    volumes:
      - ./backends/v1.conf:/etc/nginx/conf.d/default.conf:ro
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/healthz"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s

  api-v1-2:
    image: nginx:1.25
    volumes:
      - ./backends/v1.conf:/etc/nginx/conf.d/default.conf:ro
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/healthz"]
      interval: 10s
      timeout: 3s
      retries: 3

  # Canary backend (v2 - 10% traffic)
  api-v2-canary:
    image: nginx:1.25
    volumes:
      - ./backends/v2.conf:/etc/nginx/conf.d/default.conf:ro
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/healthz"]
      interval: 10s
      timeout: 3s
      retries: 3

  # Redis for distributed rate limiting
  redis:
    image: redis:7.2-alpine
    ports:
      - "6379:6379"
```

### Step 2: Nginx Configuration

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Nginx configuration file** — Nginx is controlled by a text file of *directives* (settings) ending in `;`, grouped in `{ }` blocks. `#` starts a comment. *(Nginx: "Health Checking" and "TLS Termination" above.)*

**Top-level settings** — `worker_processes auto;` — start one *worker* (a process that handles connections) per CPU core, automatically. `worker_rlimit_nofile 65536;` — let each worker have up to 65,536 *open files*; in Linux every network connection counts as an open file, so this raises the connection ceiling. `events { ... }` — settings for connection handling: `worker_connections 4096;` max connections per worker; `use epoll;` use Linux's efficient *epoll* mechanism for watching many connections at once; `multi_accept on;` accept all waiting new connections together.

**`http { ... }`** — the block holding all web-related settings.

**Upstream pools** (*upstream: "Health Checking" above*) — `stable_pool` uses `least_conn;` (fewest connections wins, from "Load Balancing Algorithms"), two servers with `weight=1` (equal share), and `keepalive 64;`, `keepalive_requests 10000;`, `keepalive_timeout 60s;` for persistent connections. `canary_pool` has the single v2 server. *(Keepalive: "Connection Pool Sizing" above.)*

**`split_clients "${remote_addr}" $backend { 10% canary_pool; * stable_pool; }`** — Hash the client's IP address and send 10% of hash values to the canary pool and everyone else (`*`) to the stable pool; the chosen name goes into the variable `$backend`. *Note (flagged):* because the key is only the client IP, one client always lands in the *same* pool, so the tutorial's 100-requests-from-one-computer test would hit a single pool rather than showing a 90/10 mix. To see a split in a quick test, include something that changes per request (like `$request_id`), as in the chapter's earlier `split_clients` example. Also, the comment mentions "Lua", but no Lua is used here.

**Rate limiting directives** — `limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/s;` — create a shared memory area called `api_limit` (10 megabytes, `10m`) that tracks each client IP (`$binary_remote_addr` is a compact form of it) and allows `100r/s` = 100 requests per second. `limit_req zone=api_limit burst=20 nodelay;` — allow a short *burst* of 20 extra requests immediately (`nodelay` = serve them without artificial waiting), reject beyond that. `limit_req_status 429;` — reject using status 429 *Too Many Requests*. *(429: "Netflix Zuul2" above.)*

**`server { listen 80; server_name _; ... }`** — One website on port 80; `_` is a catch-all name matching anything.

**`location /healthz { access_log off; return 200 '...'; add_header Content-Type application/json; }`** — Answer `/healthz` directly with status 200 and a tiny JSON body, without writing it to the access log (`access_log off`, to avoid log noise). `add_header` adds a response header; `Content-Type` tells the client the body is JSON. *Note:* the chapter's comment says this URL is not rate-limited, but `limit_req` is set at `server` level and `location` blocks inherit it, so `/healthz` is in fact rate-limited too unless it is overridden.

**`location /api/ { proxy_pass http://$backend; ... }`** — Forward to the chosen pool, using the variable. `proxy_http_version 1.1; proxy_set_header Connection "";` — HTTP/1.1 keep-alive upstream. `proxy_set_header X-Real-IP $remote_addr;` etc. — pass the real client address and name. `proxy_connect_timeout 5s;` max time to open the connection; `proxy_send_timeout 60s;` and `proxy_read_timeout 60s;` max silence while sending or reading. `add_header X-Upstream $upstream_addr;` — reveals which backend answered (for debugging the canary); `X-Cache-Status "MISS"` is just a fixed label.

</details>

```nginx
# nginx/nginx.conf
worker_processes auto;
worker_rlimit_nofile 65536;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    # Upstream pools with health checking and weighted canary
    upstream stable_pool {
        least_conn;
        server api-v1-1:80 weight=1;
        server api-v1-2:80 weight=1;
        keepalive 64;
        keepalive_requests 10000;
        keepalive_timeout 60s;
    }

    upstream canary_pool {
        server api-v2-canary:80;
        keepalive 16;
    }

    # Lua-based weighted routing (90% stable, 10% canary)
    # Using split_clients for deterministic routing
    split_clients "${remote_addr}" $backend {
        10% canary_pool;
        *   stable_pool;
    }

    # Rate limiting zone (10MB shared memory, 100 req/s per IP)
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/s;

    server {
        listen 80;
        server_name _;

        # Rate limiting: burst of 20 requests without delay, then 429
        limit_req zone=api_limit burst=20 nodelay;
        limit_req_status 429;

        # Health check endpoint (not rate-limited)
        location /healthz {
            access_log off;
            return 200 '{"status":"healthy"}';
            add_header Content-Type application/json;
        }

        # API routing with canary split
        location /api/ {
            proxy_pass http://$backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";  # Keepalive to backend

            # Forward real client IP
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $host;

            # Timeouts
            proxy_connect_timeout 5s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;

            # Add which backend served the request (for debugging canary)
            add_header X-Upstream $upstream_addr;
            add_header X-Cache-Status "MISS";
        }
    }
}
```

### Step 3: Backend Configurations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Backend configuration (fake backends)** — Instead of writing real applications, each backend is just another Nginx that answers with a fixed piece of JSON. That is enough to test routing, canaries and health checks. *(Backend, canary, stable: above.)*

**Nginx directives used** — `server { listen 80; ... }` — a website on port 80. `location /healthz { return 200 '{"status":"healthy","version":"v1"}'; ...}` — the health URL answers 200 and says its version. `location /api/ { add_header X-Version "v1"; return 200 '{...}'; }` — the API URL always returns a fixed product record. `return 200 '...'` ends processing with status 200 and that text. `add_header` attaches a header such as `X-Version`. *(Headers, JSON: "L4 vs L7" above.)*

**The JSON in the replies** — `{"version":"v1","data":{"id":42,"name":"Widget","price":19.99}}`: an object with a `version`, and a nested `data` object holding an id, a name, and a price (a decimal number). The v2 reply adds `"new_field"`, to show that the canary runs different code. `v1.conf` and `v2.conf` are two separate files, one per version. The `.conf` ending just means "configuration file".

**Why v1 vs v2** — By looking for `"version":"v1"` or `"v2"` in replies, you can count how traffic is split.

</details>

```nginx
# backends/v1.conf (stable)
server {
    listen 80;
    
    location /healthz {
        return 200 '{"status":"healthy","version":"v1"}';
        add_header Content-Type application/json;
    }
    
    location /api/ {
        add_header X-Version "v1";
        return 200 '{"version":"v1","data":{"id":42,"name":"Widget","price":19.99}}';
        add_header Content-Type application/json;
    }
}
```

```nginx
# backends/v2.conf (canary)
server {
    listen 80;
    
    location /healthz {
        return 200 '{"status":"healthy","version":"v2"}';
        add_header Content-Type application/json;
    }
    
    location /api/ {
        add_header X-Version "v2";
        return 200 '{"version":"v2","data":{"id":42,"name":"Widget Pro","price":24.99,"new_field":"available"}}';
        add_header Content-Type application/json;
    }
}
```

### Step 4: Load Testing and Canary Verification

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Shell / command line / bash** — A *shell* is a text window where you type commands to the computer; *bash* is the most common one. Lines beginning with `#` are comments (notes). A *command* is a program name followed by *flags* (options starting with `-`) and arguments.

**Load testing** — Deliberately sending lots of requests to see how a system behaves under pressure. **Canary verification** — checking that the canary receives the intended share.

**Commands, one by one:**
- `docker-compose up -d` — start every container in the file; `-d` = *detached* (in the background). `docker-compose stop api-v1-1` stops one container; `docker-compose start api-v1-1` starts it again.
- `sleep 15` — wait 15 seconds (to let health checks catch up). The comments give arithmetic: 3 checks × 10 s = 30 s to detect a failure; with `rise=2` and interval 10 s, 20 s to recover.
- `curl http://localhost/api/products` — fetch a URL. Extra flags: `-s` (*silent*, hide progress), `-o /dev/null` (throw away the body; `/dev/null` is the computer's "black hole"), `-w "%{http_code}"` (after the request, print just the status code), `-w " from: %{remote_ip}\n"` (print the server IP; `\n` = new line).
- `for i in $(seq 1 100); do ...; done` — a *loop* repeating the commands 100 times; `seq 1 100` produces numbers 1 to 100; `$(...)` substitutes a command's output; `$i` is the loop counter. `echo ""` prints an empty line.
- `| grep -o '"version":"v[0-9]*"'` — the pipe `|` sends one command's output into the next. `grep` searches text for a pattern; `-o` prints only the matching part; `[0-9]*` means "any digits". So it extracts `"version":"v1"` or `"v2"`.
- `| sort | uniq -c` — `sort` orders the lines; `uniq -c` counts runs of identical lines, giving a tally like `90 "version":"v1"`.
- `ab -n 200 -c 50 URL` — **ApacheBench**, a load-testing tool: `-n 200` total requests, `-c 50` at the same time (concurrency 50). `2>&1` merges the error stream into normal output; `| grep "Non-2xx"` picks the line showing how many replies were not 2xx (success), i.e. **429s** here. *(429, rate limiting: above.)*
- `| head -1` — keep only the first line.

**Expected results** — About 90 v1 / 10 v2 *(but see the note in Step 2 about hashing by client IP)*; about 100+ 429 responses after the burst allowance is used; and after stopping one backend, all requests still return **200** (no **502**) once failover completes. *(Failover: "Global Load Balancing" above.)*

**Traffic resumes** — After the stopped server passes enough health checks again, it is added back to rotation.

</details>

```bash
# Start the stack
docker-compose up -d

# Wait for health checks
sleep 15

# Test routing
curl http://localhost/api/products  # Should get v1 or v2 response

# Verify canary split with 100 requests
for i in $(seq 1 100); do
    curl -s http://localhost/api/products | grep -o '"version":"v[0-9]*"'
done | sort | uniq -c
# Expected: ~90 "version":"v1", ~10 "version":"v2"

# Test rate limiting
ab -n 200 -c 50 http://localhost/api/products 2>&1 | grep "Non-2xx"
# Should show ~100+ non-2xx (429) responses after burst exhausted

# Test health check failover: stop one backend
docker-compose stop api-v1-1
sleep 15  # Wait for health check to detect failure (3 checks × 10s = 30s)

# All traffic should now route to api-v1-2 and api-v2-canary
for i in $(seq 1 10); do
    curl -s -o /dev/null -w "%{http_code}" http://localhost/api/products
    echo ""
done
# All should be 200 (no 502 after failover completes)

# Restart the stopped backend
docker-compose start api-v1-1
sleep 30  # Wait for health check recovery (rise=2, interval=10s → 20s)

# Verify traffic resumes to both v1 backends
for i in $(seq 1 20); do
    curl -s http://localhost/api/products -w " from: %{remote_ip}\n" | head -1
done
```

### Step 5: Distributed Rate Limiting with Redis

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Distributed rate limiting** — Several gateway copies enforce one shared limit by using one shared counter store. *(Rate limiting, Redis: above.)*

**Sliding window** — Counting requests in "the last N seconds" counted back from *now*, instead of in fixed clock minutes. Fixed windows allow bursts at boundaries (100 at 12:00:59 and 100 at 12:01:00); sliding windows do not.

**Redis sorted set** — A Redis structure holding unique *members*, each with a numeric *score*, kept ordered by score. Here the member is a unique request ID and the score is the time. Commands used:
- `ZREMRANGEBYSCORE key 0 window_start` — delete all members with score between 0 and `window_start` (entries older than the window).
- `ZCARD key` — count the members (requests in the window).
- `ZADD key {member: score}` — add a member.
- `EXPIRE key seconds` — delete the key automatically later so old data cleans itself up.
- `ZREM key member` — delete one member.

**Pipeline** — Sending several Redis commands in one batch and getting all the answers back together; far fewer network round trips. `pipe.execute()` runs the batch and returns a list of results.

**Python constructs** *(Python basics: "Load Balancing Algorithms" above)* —
- `#!/usr/bin/env python3` — first line (*shebang*) telling Linux which interpreter runs the file; the triple-quoted text is its *docstring*.
- `import redis`, `r = redis.Redis(host='localhost', port=6379, db=0)` — use the Redis library and connect to the server at that address; `db=0` selects the first of Redis' numbered databases.
- `def check_rate_limit(identifier: str, endpoint: str, limit: int = 100, window: int = 60) -> tuple[bool, dict]` — a function taking typed inputs with defaults, returning two values: yes/no, and a dictionary of details. The `identifier` could be a user ID, API key, or IP.
- `now = time.time()` — seconds since 1970; `window_start = now - window`.
- `hashlib.md5(identifier.encode()).hexdigest()[:8]` — hash the identifier and keep the first 8 characters, producing a short, safe key name. `f"rate:{...}:{endpoint}"` builds the Redis key.
- `_, count, _, _ = pipe.execute()` — unpack four results; `_` marks the ones we ignore.
- `allowed = count < limit` — true if fewer than `limit` requests were already in the window. `remaining = max(0, limit - count - 1)`; `reset_at = int(now) + window`.
- `metadata = {...}` — a dictionary of values to return. `if not allowed:` — runs when blocked.
- `for i in range(8):` loops 8 times; `time.sleep(0.5)` pauses half a second; `print(f"...")` shows text; `"✓ ALLOWED"` is just text with symbols; `meta['remaining']` reads a dictionary value.
- `demo_rate_limiter()` — the last line calls the demo.
- **Accuracy note (flagged):** the code builds a unique member with `id(object())`, which gives a *different* number each time. When a request is rejected, the later `zrem` therefore tries to delete a member name that does not match the one added, so rejected requests remain counted. A correct version stores the member string in a variable and reuses it.

</details>

```python
#!/usr/bin/env python3
"""
Sliding window rate limiter using Redis.
Implements distributed rate limiting across multiple gateway instances.
"""

import redis
import time
import hashlib

r = redis.Redis(host='localhost', port=6379, db=0)

def check_rate_limit(
    identifier: str,     # user_id, api_key, or IP
    endpoint: str,
    limit: int = 100,    # Max requests
    window: int = 60,    # Window in seconds
) -> tuple[bool, dict]:
    """
    Sliding window rate limiter using Redis sorted sets.
    Returns: (allowed: bool, metadata: dict)
    """
    now = time.time()
    window_start = now - window
    
    # Redis key: rate:{identifier}:{endpoint}
    key = f"rate:{hashlib.md5(identifier.encode()).hexdigest()[:8]}:{endpoint}"
    
    pipe = r.pipeline()
    
    # Remove requests older than the window
    pipe.zremrangebyscore(key, 0, window_start)
    
    # Count requests in current window
    pipe.zcard(key)
    
    # Add current request (score = timestamp, member = unique ID)
    pipe.zadd(key, {f"{now}:{id(object())}": now})
    
    # Set expiry (auto-cleanup)
    pipe.expire(key, window + 1)
    
    _, count, _, _ = pipe.execute()
    
    # count is BEFORE this request; check if it would exceed limit
    allowed = count < limit
    remaining = max(0, limit - count - 1)
    reset_at = int(now) + window
    
    metadata = {
        "limit": limit,
        "remaining": remaining if allowed else 0,
        "reset_at": reset_at,
        "window_seconds": window,
    }
    
    if not allowed:
        # Don't add to sorted set if rejected (undo the zadd)
        r.zrem(key, f"{now}:{id(object())}")
    
    return allowed, metadata


# Test the rate limiter
def demo_rate_limiter():
    print("Testing distributed rate limiter (limit: 5 req/10s)")
    
    for i in range(8):
        allowed, meta = check_rate_limit(
            identifier="user-123",
            endpoint="products",
            limit=5,
            window=10,
        )
        status = "✓ ALLOWED" if allowed else "✗ BLOCKED (429)"
        print(f"Request {i+1}: {status} | remaining={meta['remaining']}")
        time.sleep(0.5)

demo_rate_limiter()
```

---

## Exercises

### Conceptual Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A question to answer yourself. Try before looking at solutions or discussing with others.

**Q1 — Algorithm analysis** — *Round robin*: each of 4 backends takes every 4th request, so 1000 requests give D about 250, and all those are stuck behind D's 2-second *full GC pause* (a total freeze while the program cleans memory) unless they queue elsewhere. *Least connections*: D's open-connection count rises while it is frozen, so new requests are steered to A–C. *(Both algorithms and GC: above.)*

**Q2 — Health check design; PostgreSQL; payment API; uptime** — *PostgreSQL* is a popular database. An external *payment API* is a third-party service you call to take payments. *99.5% uptime* means it is available 99.5% of the time; the other 0.5% of a ~720-hour month ≈ 3.6 hours (about "4+ hours" per month). If `/readyz` fails whenever the payment API is down, *all* your pods leave the pool at once and your whole service (including parts that don't need payments) goes down. Better: check only what is essential, and treat optional dependencies as *degraded*, not *not ready*. *(`/readyz`, dependencies: "Health Checking" above.)*

**Q3 — Connection draining timing** — Budget arithmetic: `terminationGracePeriodSeconds` 30 s − `preStop` sleep 5 s = 25 s for the app. The p99 request takes 8 s, so 25 s is enough for p99; requests longer than 25 s would be cut off by SIGKILL. *(All terms: "Connection Draining" above.)*

**Q4 — Anycast failure modes; withdraws the announcement; in-flight TCP connections; DNS cache** — If a PoP loses BGP connectivity it stops announcing its IP range, and routers elsewhere choose the next-best site within seconds. But **in-flight TCP connections** are tied to the old PoP and will break, because the new PoP knows nothing about them; clients reconnect. **DNS cache** is irrelevant to the Anycast IP itself: the IP does not change, the *route* does. *(Anycast, BGP, DNS cache: "Global Load Balancing" above.)*

**Q5 — Rate-limiting granularity; per-IP 100 RPS; 10 devices** — A home or office often shares one public IP via **NAT** (*Network Address Translation*: many private devices appear on the Internet with one shared address). So per-IP limits punish a whole household (too tight) while an attacker with many IPs is unaffected (too loose). Better: limit per authenticated user or API key, plus per-IP as a coarse backstop. *(Scopes: "Production Considerations" above.)*

</details>

1. **Algorithm analysis:** A load balancer uses round-robin across 4 backends. Backend D suddenly experiences a full GC pause of 2 seconds. During those 2 seconds, 1000 requests arrive at the LB. How many requests are routed to D? How many get delayed by 2+ seconds? How would least-connections behave differently?

2. **Health check design:** An API service has 3 external dependencies: PostgreSQL, Redis, and an external payment API. Your /readyz endpoint checks all three. The payment API has 99.5% uptime (4+ hours downtime/month). What happens to your service availability if health check failure on the payment API removes pods from the load balancer pool? How should you redesign the health check?

3. **Connection draining timing:** Your terminationGracePeriodSeconds is 30s. Your preStop sleep is 5s. Your application's p99 request latency is 8s. What is the maximum time your application has to drain in-flight requests? Is this sufficient? What happens to requests that started just before SIGTERM and take 8s to complete?

4. **Anycast failure modes:** A Cloudflare PoP in a region loses BGP connectivity. BGP routing withdraws the announcement from that region. How long does it take for traffic to reroute? What happens to in-flight TCP connections? What happens to clients that have DNS cache for the Anycast IP?

5. **Rate limiting granularity:** A user has 10 devices (phone, laptop, tablet, etc.) all making API requests simultaneously. Your rate limit is 100 RPS per IP. Explain why this rate limit is both too loose (doesn't protect) and too tight (hurts legitimate users). What rate limit design would handle this correctly?

### Architecture Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture exercise** — An open-ended design task: there is no single right answer; you justify your choices.

**Ex 1 — Real-time collaborative editing platform** — A product like **Google Docs** where many people edit a document at the same time and see changes instantly. It has three kinds of traffic: **WebSocket** connections (long-lived two-way channels used for the live edits), a **REST API** (a style of API that uses ordinary HTTP URLs and verbs such as GET/POST for creating and fetching documents), and **static assets** (unchanging files such as JS and CSS, ideal for a CDN). *(WebSocket: "L4 vs L7" above; static/CDN: "The Dynamic Content Problem" above.)* **Global users (US, EU, APAC)** — spread across three world regions.

**Ex 2 — Canary deployment system** — (a) send 5% of traffic to the new version; (b) *promote* (make it the 100% version) automatically if **p99 latency < 200 ms** and **error rate < 0.1%** held for 15 minutes; (c) *roll back* (return to the old version) if the error rate exceeds 1%. You must name the *monitoring* (measuring), *routing* and *automation* parts. *(Canary, p99: above.)*

**Ex 3 — Multi-tenant rate limiting** — Each *tenant* (customer company) has a plan with its own request budget: 100 RPS for a $1K/month plan, 10,000 RPS for a $50K/month enterprise plan. Questions: *data model* (how limits are stored), *Redis structure* (which Redis data types), *enforcement point* (where the check runs), and what to do when Redis is temporarily unavailable (*fail open* = allow everything, or *fail closed* = reject everything). *(Fail open: "API Gateway" above.)*

</details>

1. **Global edge design:** Design the edge architecture for a real-time collaborative document editing platform (like Google Docs). Users are global (US, EU, APAC). The application has: WebSocket connections for real-time collaboration, REST API for document management, and static assets (JS, CSS). Design the full edge stack for each traffic type.

2. **Canary deployment system:** Design a canary deployment system for an API gateway that: (a) routes 5% of traffic to the canary, (b) automatically promotes canary to 100% if p99 latency < 200ms and error rate < 0.1% for 15 minutes, (c) automatically rolls back if error rate exceeds 1%. What monitoring, routing, and automation components are needed?

3. **Multi-tenant rate limiting:** A SaaS platform has 10,000 tenants. Tenant A has a $1K/month plan (100 RPS), Tenant B has a $50K/month enterprise plan (10,000 RPS). Design the rate limiting architecture: data model, Redis structure, enforcement point, and what happens when Redis is temporarily unavailable.

### Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Quantitative** — Involving numbers and calculation.

**Weighted average** — An average where each part counts according to its share. If 40% of users have 50 ms and 30% have 120 ms, you multiply each value by its share and add: 0.40×50 + 0.30×120 + … `×` = multiply. *Weighted average latency* is the overall typical delay across all users.

**RTT** — Round-trip time between a user and the server. The exercise lists RTTs per region (US 50 ms, EU 120 ms, APAC 200 ms, other 150 ms), then asks what happens if edge PoPs in Frankfurt and Singapore cut the RTT to 20 ms for EU and APAC users. *(PoP, RTT: above.)*

**"Other"** — Users in all remaining regions, here unchanged at 150 ms.

**Little's Law** — L = λ × W: average requests in the system = arrival rate × time in system. Here: a service gets **5,000 RPS** at **20 ms** average latency, then the database slows and latency becomes **400 ms**. Parts: (a) how many requests are in flight normally; (b) how many with the slowdown if RPS stays the same; (c) what RPS keeps the in-flight count the same. *(Little's Law, RPS: "Netflix Zuul2" above; the `$L = \lambda W$` notation is explained in "What You Should Now Be Able To Explain" below.)*

**Queue depth** — Number of requests waiting inside. *Stable* means it does not keep growing.

</details>

1. **Latency improvement calculation:** A service is currently deployed in US-East-1 only. Traffic distribution: 40% US, 30% EU, 20% APAC, 10% other. RTTs to US-East: US=50ms, EU=120ms, APAC=200ms, other=150ms. If you deploy edge PoPs in EU (Frankfurt) and APAC (Singapore) that reduce RTT to 20ms for regional users, what is the weighted average latency improvement?

2. **Little's Law application:** A backend service handles 5,000 RPS at 20ms average latency. A database slowdown causes latency to increase to 400ms. Using Little's Law ($L = \lambda W$), calculate: (a) normal concurrent requests in flight, (b) concurrent requests during DB slowdown if RPS stays constant, (c) what RPS must be reduced to in order to maintain the same queue depth during the slowdown?

### Solutions to Quantitative Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — The worked answer. Check your own working against it.

**Weighted average calculation (Exercise 1)** — Current: (0.40×50) + (0.30×120) + (0.20×200) + (0.10×150) = 20 + 36 + 40 + 15 = **111 ms**. After edge PoPs, EU and APAC drop to 20 ms: 20 + 6 + 4 + 15 = **45 ms**. **Percentage reduction** = (old − new) ÷ old = 66 ÷ 111 ≈ 59%. "2.5× faster" = 111 ÷ 45 ≈ 2.5. `ms` = millisecond. The `**bold**` text is Markdown (a simple text formatting syntax) for emphasis.

**Little's Law calculations (Exercise 2)** — (a) L = λ × W = 5000 × 0.020 s = **100** requests in flight. Convert milliseconds to seconds first: 20 ms = 0.020 s. (b) Same RPS, W = 0.400 s: 5000 × 0.400 = **2000**, which is 20× more: the queues explode, memory fills, and a *cascade failure* becomes likely. (c) Keep L at 100: λ = L ÷ W = 100 ÷ 0.400 = **250 RPS**, i.e. shed 95% of traffic (reject it with **429**) to remain stable. *(Terms: "Netflix Zuul2" above.)*

**Math notation `$...$`, `\lambda`, `\times`, `\text{}`, `\mathbf{}`** — Dollar signs mark a mathematical formula in LaTeX (a typesetting language). `\lambda` is the Greek letter λ; `\times` is ×; `\mathbf{100}` is bold 100; `\text{ RPS}` is ordinary text inside a formula; `/` is division. Viewers that do not render LaTeX show the raw symbols; they mean what is described above.

</details>

**Exercise 1 — Latency improvement:**
- Current weighted average RTT: (0.40×50) + (0.30×120) + (0.20×200) + (0.10×150)
  = 20 + 36 + 40 + 15 = **111ms**
- With edge PoPs — EU users: 120ms → 20ms; APAC users: 200ms → 20ms:
  New weighted: (0.40×50) + (0.30×20) + (0.20×20) + (0.10×150)
  = 20 + 6 + 4 + 15 = **45ms**
- Improvement: 111ms → 45ms = **59% latency reduction** (2.5× faster average)

**Exercise 2 — Little's Law:**
- (a) Normal: $L = \lambda W = 5000 \times 0.020 = \mathbf{100}$ concurrent requests
- (b) DB slowdown, RPS constant: $L = 5000 \times 0.400 = \mathbf{2000}$ concurrent requests
  (20× more in flight — queues explode, memory pressure, cascade failure risk)
- (c) Target same $L = 100$ during slowdown:
  $\lambda = L / W = 100 / 0.400 = \mathbf{250 \text{ RPS}}$
  Must shed **95% of traffic** (return 429) to keep queue stable at 400ms latency

---

## Interview Questions

### Beginner Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview questions** — Typical questions employers ask when hiring engineers. They are graded *Beginner, Senior, Staff, Principal*, meaning increasing seniority and scope. Use them to test yourself: if you can explain each in your own words, you understand the chapter.

**L4 vs L7** — L4 balancers route using connection details only (IP and port) and are very fast; L7 balancers read the HTTP request and can route by path, host and header. *(Explained fully in "L4 vs L7 Load Balancing" above.)*

**Health check** — A recurring test used to remove failed servers from rotation. *(Explained in "Health Checking" above.)*

**Connection draining** — Letting in-flight requests finish before a server is removed, to avoid errors during releases. *(Explained in "Connection Draining" above.)*

**TLS termination at the load balancer** — Decrypting HTTPS at the balancer. Benefits: backends skip the cryptography work, certificates are managed in one place, and the balancer can read and route the request. *(Explained in "TLS Termination Strategies" above.)*

**API gateway vs load balancer** — A load balancer spreads traffic evenly; a gateway enforces rules (identity, limits, transformation). *(Explained in "Reverse Proxy vs API Gateway vs Service Mesh Ingress" above.)*

</details>

1. What is the difference between L4 and L7 load balancing?
2. What does a health check do, and why is it important?
3. What is connection draining and why does it matter during deployments?
4. What is TLS termination at the load balancer? What are its benefits?
5. What is the purpose of an API gateway vs a load balancer?

### Senior Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced engineer who designs components and mentors others; expected to know trade-offs and failure modes.

**Three algorithms, round-robin failure modes** — Pick any three of: round robin, weighted round robin, least connections, EWMA, consistent hash, and know when each fits. Under variable backend latency, round robin keeps sending equal traffic to a slow server, so its queue grows. *(Algorithms: "Load Balancing Algorithms" above.)*

**Zero-downtime deployments in Kubernetes; preStop hook** — Combine readiness probes, a preStop sleep, SIGTERM handling and a sufficient grace period. *(Explained in "Connection Draining" above.)*

**Anycast; BGP; PoP failure** — Many sites share an IP; BGP announcements steer users to the nearest; if a site fails its announcement is withdrawn and traffic goes elsewhere. *(Explained in "Global Load Balancing" above.)*

**Rate limiting across 100 gateway instances without a centralized coordinator** — A *coordinator* is a single component all others consult. Without one, each instance could count locally and divide the global limit by the number of instances (cheap, approximate), or share state via *gossip* (instances exchanging periodic summaries with each other); both trade accuracy for no single point of failure. A shared Redis is a (central) alternative. *(Distributed counters: "Production Considerations" above.)*

**Edge termination vs TLS re-encryption (the text calls it "passthrough re-encrypt")** — Edge termination sends plain HTTP behind the edge; re-encryption encrypts the internal hop again. Required for compliance or zero-trust networks. *(TLS strategies: above.)*

</details>

1. Explain three load balancing algorithms and when you'd use each. What are the failure modes of round-robin under variable backend latency?
2. What is connection draining and how do you implement zero-downtime deployments in Kubernetes? What is the role of the preStop hook?
3. Explain Anycast routing. How does BGP enable geographic traffic routing to the nearest PoP? What happens when a PoP fails?
4. Design a rate limiting system that works across 100 API gateway instances without a centralized coordinator. What are the trade-offs?
5. Compare edge TLS termination with TLS re-encryption (passthrough re-encrypt). When would you require re-encryption?

### Staff Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A level above senior: leads technical direction across several teams.

**2-minute GC pauses every 30 minutes; cascade effect; mitigations** — A *GC pause* (freeze while memory is cleaned) of two minutes is extreme. Health checks remove the backend, the rest take extra load, they overload and also fail checks. Mitigations include longer thresholds, passive outlier detection, a minimum-pool-size rule (*panic threshold*), and fixing the GC tuning. *(Flapping scenario: "Scenario 1" above.)*

**Multi-tenant SaaS with 10,000 tenants, 100K RPS peak; validate JWTs without calling the identity provider** — *Tenant* = a customer organisation. *Peak* = the busiest moment. **Identity provider (IdP)** = the system issuing tokens. Because a JWT carries a signature, the gateway can verify it *locally* using the IdP's public keys (fetched once from the JWKS endpoint and cached, refreshed on key rotation). No per-request call is needed. *(JWT, JWKS: "API Gateway" above.)*

**Gradient-based adaptive concurrency limiting; Little's Law** — The algorithm that shrinks the limit as latency rises. *(Explained fully in "Netflix Zuul2" above.)* *Cascade failures that fixed limits cannot prevent* — because a fixed RPS limit lets queues grow unboundedly when latency rises.

**Kong vs AWS API Gateway across 5 dimensions** — *Dimensions* = comparison axes (cost, latency, operations burden, flexibility, compliance). Which wins depends on traffic volume and team size. *(Product table: "API Gateway Product Comparison" above.)*

</details>

1. A backend service experiences 2-minute GC pauses every 30 minutes. The load balancer's health checks remove the backend during pauses and readmit it afterward. Describe the full cascade effect on the backend pool and design three mitigations.
2. Design an API gateway authentication architecture for a multi-tenant SaaS with 10,000 tenants, JWT-based auth, and 100K RPS peak traffic. How do you validate JWTs without making a call to the identity provider on every request?
3. Implement gradient-based adaptive concurrency limiting. Explain Little's Law and how it relates to the gradient calculation. How does this prevent cascade failures that fixed rate limits cannot?
4. Compare Kong (self-hosted) vs AWS API Gateway (managed) across 5 dimensions. For what traffic volume and team size does each become the better choice?

### Principal Level

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal-level question** — Open-ended system design with business impact, expected to be answered with explicit justification. *(Principal engineer: "Principal Engineer Perspective" above.)*

**Global fintech platform** — A *fintech* company provides financial services through software (payments, banking). Requirements named: **real-time payments over WebSocket**; a **REST API** for account management (*REST*: HTTP URLs and verbs, defined in "Architecture Exercises" above); a **high-security admin API** used by staff, which should be much more locked down (extra authentication, network restrictions); **global routing**; **DDoS mitigation**; **monitoring**; and **justification** of every decision.

**p50 latency; Asia-Pacific; architectural causes** — *p50* (the **median**) is the latency that half of requests beat. A 200 ms median in APAC vs competitors' 30 ms usually means traffic travels to a faraway region: the fix is edge termination, Anycast/CDN, and persistent backbone connections, without rewriting backends. *(Percentiles such as p99: "Load Balancing Algorithms" above.)*

**Service-mesh-native ingress vs standalone API gateway** — Istio's ingress (Envoy-based, understands the mesh) vs Kong (a rich product for external API management). The trade-off: the mesh ingress may suffice if you only need routing and mTLS, but you still need a gateway for developer portals, API keys and monetization. *(Both: "Reverse Proxy vs API Gateway vs Service Mesh Ingress" above.)*

**Canary promotion/rollback with statistical significance testing** — Instead of fixed thresholds, use statistics to decide whether the canary's error rate is *really* different from stable's or just random noise. *Statistical significance* = a difference too large to be plausibly chance. *Sample size* = how many requests you need before you can tell. A suitable **statistical test** compares two proportions (for example a *two-proportion z-test*, or a *chi-squared test*). *Preventing premature promotion* = refusing to promote before enough data exists (otherwise a lucky quiet period looks like success). *(Canary: "Visual Explanation" above.)*

</details>

1. Design the complete edge architecture for a global fintech platform: real-time payments (WebSocket), REST API for account management, and a high-security admin API. Include: global routing, TLS strategy, authentication architecture, rate limiting, DDoS mitigation, and monitoring. Justify every architectural decision.
2. A competitor analysis shows your product has 200ms p50 latency for users in Asia-Pacific, while competitors average 30ms. What are the architectural causes? Design a remediation plan that achieves <50ms p50 without redesigning backend services.
3. Explain the architectural trade-offs between a service-mesh-native ingress (Istio IngressGateway) and a standalone API gateway (Kong). Under what circumstances does the service mesh ingress make the API gateway redundant? When are both necessary?
4. Design a canary deployment system that automatically evaluates and promotes/rolls back based on statistical significance testing of error rate differences. What sample sizes are needed, what statistical test is appropriate, and how do you prevent premature promotion?

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A short recap of the whole chapter.

**The edge stack as layers** — Four layers with distinct jobs: *global routing* (Anycast/GeoDNS, nearest region), *regional L7 load balancing* (Nginx/ALB, reads the request and balances), *API gateway* (Kong/Envoy: identity, limits, policy), *service mesh ingress* (Istio: controlled entry to internal services). *(Each: explained in "Visual Explanation: Full Edge Architecture Stack" above.)*

**Algorithm guidance** — *Round robin* for uniform work, *Peak EWMA* for variable latency, *consistent hashing* for cache locality. *(Explained in "Load Balancing Algorithms" above.)*

**Health checking rules** — Separate **liveness** (is it alive) from **readiness** (can it serve), set timeouts from real p99 latency, and require several consecutive failures before removal to prevent **flapping**. *(Explained in "Health Checking" above.)*

**Zero-error deployments** — Combine a `preStop` hook (a pause before shutdown), `terminationGracePeriodSeconds` (the shutdown time budget), and `server.Shutdown(ctx)` (Go's call that stops new connections and waits for in-flight ones). Without these, each rolling deployment produces **502** errors. *(Explained in "Connection Draining" above.)*

**Gradient-based adaptive concurrency limiting** — Using Little's Law to shrink the concurrency limit when latency rises: if latency doubles, halve the limit, so queues cannot explode. Fixed limits cannot adapt. *(Explained in "Netflix Zuul2" above.)*

**Global edge** — Anycast, CDN, or multi-region active-active as the baseline for global products; "200ms+ difference" between Sydney→US-East and Sydney→local PoP is mostly the speed of light, and "60% of the world's internet users" is the text's rough claim that most users live far from US-East. *(Explained in "Global Load Balancing" above.)*

</details>

The edge is where internet traffic enters your system — and every architectural decision here has global, immediate consequences for every user. The edge stack is not a single component but a layered architecture: global routing (Anycast/GeoDNS), regional L7 load balancing (Nginx/ALB), API gateway (Kong/Envoy), and service mesh ingress (Istio), each with a distinct and non-overlapping responsibility.

Load balancing algorithm selection matters more at scale: round-robin is correct for uniform workloads, EWMA-based Peak EWMA is correct for variable latency environments, and consistent hashing is correct for cache locality. Health checking must distinguish liveness from readiness, use timeouts calibrated to real p99 latency, and require multiple consecutive failures before pool removal to prevent flapping.

Connection draining and graceful shutdown are the mechanism for zero-error-rate deployments. Without them, every rolling deployment causes 502 errors for a percentage of in-flight requests. The combination of preStop hooks, terminationGracePeriodSeconds, and `server.Shutdown(ctx)` achieves zero-error deployments.

Gradient-based adaptive concurrency limiting — Netflix Zuul2's approach — uses Little's Law to automatically calculate the safe concurrency limit based on measured backend latency. When backend latency doubles, the limiter halves the concurrency limit, preventing queue explosion. Fixed rate limits cannot achieve this because they don't adapt to backend health.

Global edge (Anycast, CDN, multi-region active-active) is not a scaling optimization — it is the minimum viable architecture for a truly global product. The 200ms+ latency difference between routing from Sydney to US-East vs Sydney to a local PoP is the difference between a product that feels fast and one that feels sluggish for 60% of the world's internet users.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — A checklist of things you should now be able to explain aloud. If one is fuzzy, return to the named section.

**L4 vs L7** — L4 is faster but cannot see HTTP content; L7 can route by path/header/weight but runs two TCP connections (client-to-LB and LB-to-backend). *(Defined in "L4 vs L7" above.)*

**EWMA score formula `$\text{score} = \text{ewma\_latency} \times (\text{active\_requests} + 1)$`** — Mathematical notation between `$ ... $` (LaTeX). `\text{...}` = plain words, `\_` = an underscore, `\times` = ×. It says: *score = average recent latency × (number of requests in progress + 1)*. A slow or busy backend gets a higher score, so the balancer picks others, i.e. it routes around degraded servers. The *decay constant* controls how fast old measurements are forgotten, hence how fast the balancer adapts. *(Peak EWMA: "Load Balancing Algorithms" above.)*

**Connection draining sequence** — Kubernetes sends SIGTERM → the `preStop` hook runs → the load balancer deregisters the pod → the app drains in-flight requests → clean exit. Skipping any step causes errors. *(Explained in "Connection Draining" above.)*

**Anycast routing** — Several PoPs announce the same IP through BGP; users reach the nearest, failover is fast, and it differs from GeoDNS (which depends on DNS answers and caches). *(Explained in "Global Load Balancing" above.)*

**Gradient concurrency limiting; `$L = \lambda W$`; `$W_{min} / W_{current}$`** — Little's Law: L = λ × W (requests in system = arrival rate × time in system). The *subscript* notation `W_{min}` means "W, the minimum", and `W_{current}` is the current value; their ratio is the gradient, the safe load-reduction factor. *(Explained in "Netflix Zuul2" above.)*

**Edge architecture layering** — Load balancer, API gateway and service mesh ingress are different components with non-overlapping jobs; small teams can use fewer layers. *(Explained in "Reverse Proxy vs API Gateway vs Service Mesh Ingress" above.)*

</details>

- **L4 vs L7:** Why L4 is faster but blind to HTTP content, why L7 enables path/header/weight routing at the cost of two TCP sessions, and which protocol types require each
- **EWMA load balancing:** Why $\text{score} = \text{ewma\_latency} \times (\text{active\_requests} + 1)$ automatically routes around degraded backends, and how the EWMA decay constant controls adaptation speed
- **Connection draining mechanics:** The exact sequence of events (Kubernetes SIGTERM → preStop hook → LB deregistration → application drain → clean exit) and why skipping any step causes deployment errors
- **Anycast routing:** How BGP route announcements from multiple PoPs with the same IP cause "nearest PoP" routing, how fast failover occurs on PoP failure, and why it's fundamentally different from GeoDNS
- **Gradient concurrency limiting:** How Little's Law ($L = \lambda W$) explains why queue depth explodes when latency increases at constant throughput, and why the gradient $= W_{min} / W_{current}$ computes the safe load reduction factor
- **Edge architecture layering:** Why the load balancer, API gateway, and service mesh ingress are distinct components with non-overlapping responsibilities, and the minimum viable configuration for teams at different scales

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 32 — Query Optimization and Database Performance Engineering** — The next chapter is about what happens *after* the edge: the request reaches a database, and the database must answer quickly.

**Database** — A program that stores data in an organised way and answers questions about it. **Query** — one question or command sent to a database (e.g. "find product 42"). **Query optimization** — making queries run faster. **Performance engineering** — deliberately measuring and improving speed.

**PostgreSQL** — A very popular open-source relational database (data held in tables of rows and columns, queried with SQL).

**Query planner / execution plan / cost-based optimizer** — When you send a query, the database *plans* how to answer it, choosing among many possible methods, and the result is an *execution plan* (a step list). A *cost-based optimizer* estimates the cost of each candidate plan and picks the cheapest.
- *Analogy:* a GPS choosing the quickest route.

**`EXPLAIN ANALYZE`** — A PostgreSQL command that shows the plan the database chose and actually runs the query to report real timings, so you can see why one query takes 1 ms and another 30 seconds.

**Row count estimate / statistics / `pg_statistic`** — The optimizer guesses how many rows each step will touch using stored summaries (*statistics*) about the data, kept in a table named `pg_statistic`. **Stale statistics** are out-of-date summaries, which cause bad guesses and bad plans.

**Sequential scan vs index scan** — A *sequential scan* reads every row of a table; an *index scan* uses an **index** (a sorted lookup structure, like a book's index) to jump to matching rows. Wrong guesses can pick the slow one.

**Plan stability** — Keeping the same good plan for critical queries so it does not suddenly change to a bad one.

**Index types: B-tree, partial, expression, covering** — A **B-tree** is the standard sorted index; a *partial index* covers only some rows; an *expression index* indexes a computed value (like the lower-case of a name); a *covering index* contains all the columns a query needs so the table need not be visited. **Write amplification** — each extra index must also be updated on every write, so *over-indexing* slows writes.

**N+1 query problem** — A common bug: the program runs one query to fetch a list (the "1"), then one more query *per item* (the "N"), causing hundreds of needless queries instead of one.

**Connection pool exhaustion** — Running out of database connections in the pool (connection pooling: "Visual Explanation" above) because too many requests hold them.

**`pg_stat_statements`** — A PostgreSQL extension that records how often each query runs and how long it takes, so you can find the *top 10 queries using 80% of CPU* (a typical pattern: few queries cause most load).

**Anti-pattern** — A common approach that looks sensible but reliably causes trouble. **At scale** — with large data and traffic.

**Instagram, Shopify, GitLab examples** — *Instagram* (photo-sharing app) with *30 billion rows*; *Shopify* (online-store platform) using **multi-tenant sharding** (many customers share a system, and data is split into pieces called *shards* across several databases); *GitLab* (code-hosting platform) with *500 GB* tables (GB = gigabyte, about a billion bytes). **Production-grade** — good enough to run real, large systems.

</details>

**Chapter 32 — Query Optimization and Database Performance Engineering**

Having covered how traffic reaches your services (edge architecture), Chapter 32 dives into what happens when those requests reach the database: how the query planner generates execution plans, why `EXPLAIN ANALYZE` output reveals the difference between a 1ms query and a 30-second query, and how to systematically identify and fix the 10 most common performance anti-patterns at scale. We will examine PostgreSQL's cost-based optimizer: how it estimates row counts (using statistics in pg_statistic), why stale statistics cause catastrophically wrong plans (sequential scan instead of index scan), and how to force plan stability for critical queries. We will cover index strategies — when B-tree is wrong and partial indexes, expression indexes, or covering indexes are right — and the write amplification cost of over-indexing. We will analyze N+1 queries (the single most common application performance bug), connection pool exhaustion patterns, and how to read `pg_stat_statements` to identify the top 10 queries consuming 80% of database CPU. Real examples from Instagram (30 billion rows), Shopify (multi-tenant sharding), and GitLab (500GB tables) illustrate production-grade optimization at scale.
