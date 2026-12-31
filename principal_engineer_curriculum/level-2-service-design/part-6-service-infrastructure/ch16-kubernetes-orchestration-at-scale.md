# Chapter 16 — Kubernetes: Orchestration at Scale

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson in this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 16. It builds on earlier chapters, but the boxes like this one re-explain every term so you can read it on its own.

**Kubernetes (K8s)** — A free, open-source tool (originally created at Google) whose job is to run and look after programs on a whole group of computers instead of just one. You tell it what you want ("keep 3 copies of my shopping-cart program running"), and it does the starting, stopping, and repairing for you. People shorten the name to "K8s" because there are 8 letters between the K and the s. It is the subject of this whole chapter.
- *Analogy:* a restaurant manager who keeps every table staffed, replaces a waiter who calls in sick, and moves staff around when it gets busy — without the owner having to do any of it by hand.

**Orchestration** — Automatically coordinating many moving parts so they work together, the way a conductor coordinates an orchestra. In computing it means automatically starting, stopping, connecting, moving, and repairing many programs spread across many computers.

**At scale** — "Scale" means size. Running "at scale" means running with very many computers, programs, or users — the point where hand-made, one-off solutions stop working and you need automation.
- *Example:* restarting one program by hand is easy. Restarting 5,000 of them every time a computer breaks is not — that is "at scale".

**Advanced → Expert** — A difficulty label. The arrow (→) means "going from … to …": the chapter starts at the "advanced" level and climbs to "expert". *Advanced* means it goes into fine detail that many working programmers never learn. *Expert* means it covers the subtle corner cases that even experienced engineers get wrong. Every term is explained in these boxes, and it is perfectly normal to read tricky parts twice.

</details>

Advanced → Expert

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Computer / server** — A *computer* stores information and follows precise instructions. A *server* is simply a computer whose job is to answer requests from other computers (for example, sending you a web page). Servers usually sit in big warehouses called data centres and run day and night.

**Program** — A set of written instructions that a computer follows to do one job, such as a web browser or the code behind an online shop. A program that has been started and is working is said to be *running*.

**Network** — A set of computers connected by cables or Wi-Fi so they can send each other messages. The Internet is a giant network of networks.

**Operating system (OS)** — The master program on a computer that manages its physical parts (processor, memory, disk) and decides which other programs get to use them and when. Windows, macOS, Android, and Linux are operating systems.
- *Analogy:* the building manager who hands out rooms, electricity, and water to all the tenants and stops them fighting over them.

**Distributed system** — Many computers cooperating over a network so that, to the user, they look like one single service. Google Search, Netflix, and online banking are all distributed systems.
- *Why it matters:* the chapter calls Kubernetes "the operating system of distributed systems" — an OS manages one computer's resources; Kubernetes manages the resources of a whole *group* of computers.

**Container** — A packaged-up program together with everything it needs to run (its libraries and settings), walled off from other programs on the same computer so they cannot interfere with each other. It is lighter than a full virtual computer because all containers share the one operating system underneath.
- *Analogy:* a shipping container: whatever is inside, the outside has a standard shape, so any ship (computer) can carry it and cargo from different customers does not mix.

**Node** — One computer (physical or a rented "virtual" one) that is part of a Kubernetes group. Nodes are the machines where the actual work runs.

**Cluster** — The whole group of nodes managed together by Kubernetes, treated as one big pool of computing power.
- *Analogy:* a fleet of taxis managed by one dispatch office.

**Pod** — Kubernetes's smallest unit of "a thing that runs": a wrapper around one or more containers that always live together on the same node and share a network address. Most pods contain a single container, so you can think of "a pod" as "one running copy of a program".

**Workload** — A program (or batch of programs) that you ask the cluster to run. "Workloads" is the general word for everything running on the cluster.

**Microservice** — A style of building an application as many small programs, each doing one job (payments, search, login) and talking to each other over the network, instead of one giant program.
- *Example:* an online shop with separate "orders", "payments", and "inventory" services.

**Database** — A program that stores information in an organised way so it can be saved, searched, and updated quickly and safely (for example, all customer accounts).

**Cache** — A small, fast place that keeps copies of frequently needed data so you do not have to fetch it from the slow original source each time.
- *Analogy:* keeping your most-used spices on the counter instead of walking to the pantry every time.

**Service mesh** — An extra layer of helper programs that sit beside your microservices and manage how they talk to each other (encrypting traffic, retrying failures, collecting statistics). It is the subject of Chapter 15 and it runs *on top of* Kubernetes.

**Control plane** — The "management brain" of a Kubernetes cluster: a handful of programs that store what you want, decide where things run, and keep reality matching your wishes. The computers doing the actual work (the nodes) are called the *data plane* or *worker nodes*.
- *Analogy:* head office (control plane) versus the branch shops (worker nodes).

**API / API server** — An *API* (Application Programming Interface) is a menu of requests one program can make to another, with rules for how to ask. The *API server* is the front door of Kubernetes: every command, every internal component, and every tool talks to the cluster by sending requests to it.

**Scheduler** — The Kubernetes component that decides *which node* each new pod should run on, by checking which nodes have enough free room and which rules apply.
- *Analogy:* a hotel receptionist assigning each arriving guest to a suitable room.

**etcd** — A small, very reliable database used by Kubernetes to store *all* of its records (what should be running, where, with what settings). If the cluster is a company, etcd is the official filing cabinet. The name is pronounced "et-see-dee".

**Consistency (strong vs eventual)** — When data is copied to several places, *consistency* describes whether everyone sees the same value at the same time. *Strong* (or strict) consistency means once a change is made, every reader sees it immediately. *Eventual* consistency means readers might see old data for a short while, but everything agrees in the end.
- *Analogy:* a strongly consistent notice board has one official copy everyone reads; an eventually consistent one is like news spreading by word of mouth — slower, but it reaches everybody.

**Linearizability** — The strictest kind of strong consistency: all operations behave as if they happened one at a time, in a single agreed order, and a read always sees the latest finished write. Think of it as "the system acts like there is only one copy of the data".

**Node failure / failing** — A computer crashing, losing power, or becoming unreachable. At large scale, computers fail every day, so the system must expect it.

**Guarantee** — A promise about behaviour that is always true. Knowing what Kubernetes *does not* guarantee is as important as knowing what it does.

**Principal Engineer** — A very senior engineering role, typically someone who designs systems across a whole company and is responsible for the hard trade-offs. The curriculum is aimed at building that level of judgement.

**"Table stakes"** — An expression borrowed from poker, meaning the minimum required just to take part. "It runs on Kubernetes is table stakes" means merely using it earns no credit — real expertise is understanding how it works.

**Must Know** — The curriculum's top importance rating: do not skip this chapter.

</details>

**Must Know** — Kubernetes is the operating system of distributed systems. It is where microservices, databases, caches, and service meshes actually run. Understanding Kubernetes at the Principal Engineer level means understanding why it makes the decisions it does: how the scheduler places pods, why the control plane uses an eventually consistent model (not a strongly consistent one), how etcd's linearizability is the foundation of Kubernetes correctness, and what happens to your workloads when nodes fail, the API server restarts, or the scheduler goes down. "It runs on Kubernetes" is table stakes. "I understand what Kubernetes guarantees, what it doesn't, and how to run it reliably at scale" is Principal Engineer territory.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already understand before starting. This section lists earlier chapters whose ideas this chapter builds on. If you have not read them, the explanations below give you just enough to follow along.

**Chapter 5 — Infrastructure Networking** — The chapter about how computers in a data centre are connected and how traffic is steered between them. Its three ideas used here:
- **CNI (Container Network Interface)** — A standard "plug-in socket" that lets different networking add-ons give containers their own network addresses so containers on different computers can talk to each other.
- **Load balancer** — A traffic director that spreads incoming requests across several identical copies of a program so none gets overwhelmed and a dead copy is skipped. *Analogy:* the host at a restaurant sending each new group to a free table.
- **DNS (Domain Name System)** — The Internet's phone book: it turns a human-friendly name like `shop.example.com` into the numeric address (IP address) that computers actually use. Inside Kubernetes, DNS also lets programs find each other by name.

**Chapter 8 — Consistency, Consensus** — The chapter about how several computers agree on one truth even when some fail.
- **Consensus** — A procedure by which a group of computers reaches a single agreed decision despite crashes and lost messages.
- **Raft** — A well-known, relatively easy-to-understand consensus procedure. The group elects a *leader*; the leader records every change and only counts it as final once a majority of the group has also recorded it. etcd uses Raft, which is why etcd can be trusted as the cluster's single source of truth.

**Chapter 10 — Observability** — The chapter about seeing what is going on inside running systems.
- **Observability** — How well you can understand what a system is doing from the outside, using measurements, logs, and traces.
- **Metrics** — Numbers measured over time (CPU use, requests per second, memory used). "Node/pod metrics" are those numbers for each computer and each pod.
- **Prometheus** — A very popular free tool that regularly collects ("scrapes") metrics from programs, stores them, and lets you chart them and set alerts. Kubernetes and Prometheus are very often used together.

**Chapter 15 — Service Mesh** — The chapter about the helper layer that manages communication between microservices (see the "Importance" block above for what a service mesh is).
- **Sidecar** — A helper container that runs inside the same pod as your main container, like a motorcycle's sidecar riding alongside.
- **Sidecar injection** — The automatic insertion of that helper container into each pod when it is created, so you do not have to add it by hand.

</details>

Chapter 5 — Infrastructure Networking (CNI, load balancers, DNS)
Chapter 8 — Consistency, Consensus (Raft — etcd uses it)
Chapter 10 — Observability (node/pod metrics, Prometheus integration)
Chapter 15 — Service Mesh (runs on Kubernetes, sidecar injection)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Learning objective** — A statement of what you will be able to do after finishing. Treat the list as a checklist to test yourself against at the end.

**Pod, node, cluster, control plane, API server, etcd, scheduler** — *(each explained fully in "Importance" above.)* In one line: a pod is one running copy of a program; a node is a computer; the cluster is all nodes together; the control plane (API server, etcd, scheduler, controller manager) is the management brain.

**Controller / controller manager** — A *controller* is a small loop-running program that watches one kind of thing in the cluster and fixes any difference between what you asked for and what exists. The *controller manager* is the single program that hosts many such controllers (one for pods-in-groups, one for deployments, one for jobs, and so on).
- *Analogy:* a thermostat: you set 21 degrees, it keeps measuring and heating or cooling until the room matches.

**Desired state vs actual state** — *Desired state* is what you declared you want ("3 copies running"). *Actual state* is what is really happening right now ("2 copies running"). Most of Kubernetes is about shrinking the gap between the two.

**Reconciliation loop** — The never-ending cycle a controller runs: look at the actual state, compare it to the desired state, and do whatever is needed to close the gap. "To reconcile" means to make two things agree.

**Converge** — To move closer and closer until two things meet. Controllers "converge" the actual state toward the desired state.

**Resource requests and limits** — Two numbers you attach to a pod for CPU and memory. A *request* is the amount you ask the cluster to reserve for it; a *limit* is the most it is allowed to use.
- *Analogy:* booking a hotel room for 2 guests (request) while the fire code says never more than 4 people inside (limit).

**CPU / memory** — The *CPU* is the chip that carries out instructions (the computer's brain); *memory* (RAM) is its fast short-term workspace where running programs keep their data. Both are finite, so sharing them fairly is a main job of Kubernetes.

**OOM kill / OOM killer** — *OOM* stands for "Out Of Memory". When a computer runs out of memory, the operating system's *OOM killer* forcibly stops a program to free some up. Programs that exceed their memory limit are killed this way.

**CPU throttling** — When a program tries to use more CPU time than its limit, the system makes it wait. The program is not killed, only slowed down.

**Node affinity / pod affinity / anti-affinity** — Rules about *where* pods may or should be placed. *Node affinity* says "prefer or require nodes with certain labels". *Pod affinity* says "place me near certain other pods". *Anti-affinity* says "keep me away from certain other pods".
- *Analogy:* seating rules at a wedding: "put the family together; keep these two guests at different tables".

**Taints and tolerations** — A *taint* is a "keep out" mark on a node; a pod can only land there if it carries a matching *toleration* ("I accept that mark"). Used to reserve special nodes (for example those with expensive graphics cards) for the right pods.

**IP address** — The numeric address of a device on a network, like `10.244.0.5`, which lets messages find their destination. Every pod gets its own.

**Service (Kubernetes)** — A stable address and name in front of a changing set of pods. Pods come and go and change addresses; the Service stays fixed and forwards requests to whichever pods currently exist.

**DNS** — The naming system that turns names into IP addresses *(explained fully in "Prerequisites" above)*. Inside the cluster it lets pods find Services by name.

**Ingress / Gateway API** — Two ways of letting traffic from *outside* the cluster (the public Internet) reach Services inside it, following routing rules such as "requests for `/orders` go to the order service".

**HPA (Horizontal Pod Autoscaler)** — Automatically *adds or removes pod copies* depending on load. "Horizontal" means more copies side by side.

**VPA (Vertical Pod Autoscaler)** — Automatically adjusts *how big* each pod is (its CPU and memory requests). "Vertical" means a bigger or smaller single copy.

**Cluster autoscaling** — Automatically adding or removing *whole nodes* (computers) from the cluster depending on how much room the pods need.

**Rolling update** — Replacing running copies of a program with a new version a few at a time, so the service never goes completely offline.
- *Analogy:* repainting a long fence one section at a time while people can still walk along it.

**Pod disruption budget (PDB)** — A rule you set saying "never let fewer than N copies of this program be available during planned maintenance". It limits how many pods may be taken away at once.

**Readiness gate** — An extra condition a pod must satisfy before it is allowed to receive traffic, beyond the normal readiness check (a *readiness probe* is a regular test Kubernetes runs asking a pod "are you ready to receive customer traffic?").

**Zero-downtime deployment** — Releasing a new version without any moment when users cannot use the service.

**RBAC (Role-Based Access Control)** — A permission system in which people and programs are given *roles*, and each role lists what actions are allowed. "Designing RBAC" means deciding who may do what in the cluster.
- *Analogy:* staff badges at an office: cleaners' badges open the supply room, not the finance vault.

**Security policy** — A written rule restricting what pods are allowed to do (for example, "must not run with administrator powers").

**Production** — The live environment that real customers use, as opposed to test environments. Mistakes in production cost real money and trust.

**Failure mode** — A particular way in which something can break. Learning to recognise failure modes lets you diagnose quickly.

**CrashLoopBackOff** — A pod status meaning a program keeps starting, crashing, and being restarted, with Kubernetes waiting longer ("backing off") between each attempt.

**OOMKilled** — A pod status saying the program was stopped for exceeding its memory limit.

**ImagePullBackOff** — A pod status meaning Kubernetes cannot download the program's packaged image (wrong name, no permission, or the image store is unreachable) and is retrying with growing delays. An *image* is the stored, ready-to-run package from which containers are created.

**Pending** — A pod status meaning "accepted, but not yet placed on any node" — usually because no node currently fits it.

**Etcd degradation** — etcd becoming slow, full, or unhealthy, which slows or stops the whole cluster's management functions.

</details>

By the end of this chapter you will be able to:

1. Describe the Kubernetes control plane components — API server, etcd, scheduler, controller manager — and explain what each does and what happens when each fails.
2. Explain the reconciliation loop model: how controllers continuously converge actual state to desired state.
3. Describe how the scheduler places pods: resource requests/limits, node affinity, pod affinity/anti-affinity, taints and tolerations.
4. Explain Kubernetes networking: how pods get IPs, how Services route traffic, how DNS works within a cluster, and how Ingress/Gateway API exposes services externally.
5. Design resource requests and limits correctly — why wrong limits cause OOM kills and CPU throttling.
6. Explain horizontal pod autoscaling (HPA), vertical pod autoscaling (VPA), and cluster autoscaling — when each applies.
7. Apply zero-downtime deployment strategies: rolling updates, pod disruption budgets, readiness gates.
8. Design RBAC and security policies for a production Kubernetes cluster.
9. Diagnose common Kubernetes failure modes: CrashLoopBackOff, OOMKilled, ImagePullBackOff, Pending pods, and etcd degradation.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Payment service** — A program whose job is to charge customers' cards and record the result. It is a good example because downtime means lost money.

**Deployment / deploy** — To *deploy* is to release a new version of a program onto the live computers. In Kubernetes a *Deployment* is also the name of an object that describes "run this many copies of this program, and here is how to upgrade them".

**Version (v1, v2)** — A numbered edition of a program. The new version replaces the old one.

**Pod, node, control plane, cluster** — *(explained fully in "Importance" above)* — pod: one running copy of a program; node: a computer; cluster: all the computers together.

**Rolling update** — Replacing old copies with new ones a few at a time *(explained fully in "Learning Objectives" above)*.

**Readiness probe** — A regular health check Kubernetes performs on a pod to ask "are you ready to receive customer traffic?". If the answer is no, the pod gets no traffic. (Details later in "5. Rolling Deployments and Zero-Downtime Strategies".)
- *Analogy:* a restaurant host asking a new cook "are you set up at your station?" before sending orders.

**Ready / not-ready** — The two answers to a readiness probe. A *ready* pod gets traffic; a *not-ready* pod does not.

**Configuration error** — A mistake in the settings (not in the program's logic) — for instance a wrong web address or a typo in a setting — that stops the program from working properly.

**Terminated** — Stopped and removed. Old pods "terminated" too early means the old, working copies were shut down before the new ones were ready.

**Traffic / served** — *Traffic* is the stream of requests from users. A service "serves" traffic by answering them.

**Outage** — A period when a service is unavailable or badly broken for users.

**Pod disruption budget** — A rule limiting how many pods can be taken down at once *(explained fully in "Learning Objectives" above)*.

**CPU / "0.1 CPU" / "8 CPU"** — A CPU count says how many processor cores' worth of computing power. In Kubernetes, 1 CPU = one core; 0.1 CPU = one tenth of a core; 8 CPU = eight cores at full speed. *(CPU explained fully in "Learning Objectives" above)*

**Memory, MB, GB** — *Memory* is the working space where running programs keep their data. A *byte* is one character's worth of storage; MB (megabyte) is about a million bytes; GB (gigabyte) is about a billion bytes. So "128 MB" is small and "12 GB" is 100 times more.

**Batch job** — A program that runs from start to finish on a big chunk of data and then stops, as opposed to a service that runs forever answering requests (for example, a nightly report or a data-analysis run).

**Data science team** — A group that analyses large datasets and trains prediction models; their jobs are often very hungry for CPU and memory.

**Requests/limits** — The reserved and maximum amounts for CPU/memory *(explained fully in "Learning Objectives" above)*. The story shows what happens when the declared request (0.1 CPU) is far below real use (8 CPU).

**Scheduled (on a node)** — Placed there by the scheduler *(see "Importance")*.

**Kernel** — The core of the operating system, the part that directly controls memory, CPU, and devices. "The kernel" decides what happens when memory runs out.

**OOM killer** — The kernel's emergency feature that kills a program to reclaim memory *(explained fully in "Learning Objectives" above)*. The kernel picks victims by its own rules, so innocent programs (the payment service) can be killed because of a different program's greed.

**Instance** — One running copy of something. "Payment-service instances" are running copies of the payment program.

**Preventable** — Avoidable if you configure things correctly; the section's point is that these outages are not bad luck.

**Powerful because it decides automatically** — Kubernetes makes placement and restart decisions on its own. That saves human effort but means a wrong configuration is carried out automatically and confidently.

</details>

A team deploys a new version of their payment service. The rolling update starts. The new pods fail their readiness probe (a configuration error). Kubernetes doesn't know this is a problem — it sees the pods as not-ready and holds back traffic. But the old pods have already been terminated (the deployment progressed too fast). For 90 seconds, the payment service has zero ready pods. No traffic is served. This is a real pattern that causes production outages — preventable with a correct rolling update configuration and pod disruption budgets.

Or: A data science team runs a batch job that requests 0.1 CPU and 128 MB memory but actually uses 8 CPU and 12 GB memory (requests/limits not set correctly). The job gets scheduled on a node with 8 other pods. The node's memory exhausts. The kernel OOM killer fires. It kills pods: some of them are payment-service instances. Payment service outage — caused by an unrelated batch job.

Kubernetes is powerful precisely because it makes so many decisions automatically. Those automatic decisions can hurt you if you don't understand them.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simplified picture in your head of how something works, good enough to predict what it will do. This section hands you the one picture that explains most of Kubernetes.

**Control loop (feedback loop)** — A cycle that repeatedly measures a situation, compares it with a target, and takes corrective action. A thermostat, a cruise control in a car, and Kubernetes all work this way.

**Component** — One part of a larger system. Kubernetes components include the scheduler, the controller manager, and so on.

**Reconciliation loop / actual vs desired state** — The measure–compare–act loop Kubernetes uses *(explained fully in "Learning Objectives" above)*.

**ReplicaSet** — A Kubernetes object whose only job is "keep exactly N identical pod copies alive". If one dies, the ReplicaSet's controller creates a replacement. A *replica* is simply one copy.

**Deployment** — A higher-level object that manages ReplicaSets so it can upgrade a program version by version *(see "Why This Matters" above)*. You normally create a Deployment, which creates a ReplicaSet, which creates pods.

**HPA** — The autoscaler that changes the number of copies to match load *(explained fully in "Learning Objectives" above)*.

**Event-driven** — A design in which code runs *only when a specific event happens* ("when X happens, do Y"). If the event is missed, nothing happens.
- *Contrast:* Kubernetes is *level-driven*: it checks the whole situation repeatedly, so even if it missed an event, the next check notices the gap.

**Continuously convergent** — Always moving toward the target state and never "finished"; it keeps re-checking and re-applying forever. This is the practical meaning of "self-healing".

**Self-heals** — Repairs problems automatically without a human. A crashed pod is replaced because the loop notices "actual (2) < desired (3)".

**Propagate (propagation)** — To spread through a system step by step. A change "propagates gradually" because each controller notices it on its own schedule, so the full effect takes a little time (this is related to *eventual consistency* *(explained fully in "Importance" above)*).

**Human intervention** — A person having to step in. The goal of the model is that routine failures need none.

</details>

> **Kubernetes is a control loop system. Every component — scheduler, deployments, ReplicaSets, HPA — runs a reconciliation loop: observe actual state, compare to desired state, act to close the gap. This is not event-driven (no "do this when X happens") — it is continuously-convergent. The system never "knows" it's done; it continuously checks and re-applies. Understanding this model explains everything: why failed pods restart (the ReplicaSet controller sees actual < desired), why resource changes propagate gradually (each controller reconciles at its own rate), and why Kubernetes self-heals without human intervention.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy / intuition** — A comparison to something familiar that gives you a feel for an idea before the details. The "facilities management team" is such an analogy and is not literal.

**Blueprint (desired state)** — The architect's plan that says what the building should look like. In Kubernetes, the blueprint is the YAML description (see next entries) of what should be running. *(desired state explained fully in "Learning Objectives" above)*

**Declarative** — Describing the *result you want* rather than the steps to get there ("there must be 3 copies") — as opposed to *imperative*, which means listing the steps ("start copy A, then start copy B…"). Kubernetes is declarative.

**YAML** — A plain-text file format for writing settings as indented lists of `name: value` pairs. Kubernetes blueprints are written in YAML. You will see it throughout this chapter; indentation shows what belongs inside what.

**`kubectl`** — The command-line program ("kube control", often pronounced "kube-cuttle") you type in a terminal to talk to a Kubernetes cluster: list pods, apply changes, read logs, and so on. A *command line* is a text window where you type instructions to the computer.

**`kubectl apply`** — The command that sends your blueprint (a YAML file) to the cluster: "make reality match this". Run it again after editing the file and the cluster adjusts.

**etcd (as blueprint storage)** — The cluster's filing cabinet holding the blueprint *(explained fully in "Importance" above)*. Controllers read from it (through the API server), so when you update the blueprint they notice and act.

**Controllers (the facilities team)** — The reconciliation loops that walk the cluster and fix differences *(explained fully in "Learning Objectives" above)*.

**Evict** — To remove a pod from a node (forcing it to leave). The evicted pod is then rescheduled elsewhere.

**Reschedule** — To place a pod on a (different) node again.

**Resource drift** — Reality slowly wandering away from the blueprint (for example someone manually changed a setting). Controllers correct drift.

**Pod spec** — The *specification* (the written description) of a pod: which container image, how much CPU and memory, which settings. "Update the pod spec" means change that description.

**`region=us-east` / labels** — A *label* is a small tag in `key=value` form attached to objects (here, nodes). Labels let you pick things out by tag. `region=us-east` is the tag saying "this node is in the US East region". A *region* is a geographic area where a cloud provider has data centres.

**2 CPU and 4 GB RAM** — The size of each pod: 2 processor cores' worth of compute and 4 gigabytes of memory. *RAM (Random Access Memory)* is the fast, temporary working memory of a computer.

**Room requirements, occupancy rules** — In the analogy, "room requirements" are the affinity rules and "occupancy rules" are the taint/toleration rules *(both explained fully in "Learning Objectives" above)*.

**Available space (CPU/memory)** — How much processor and memory is still unreserved on a node.

</details>

Think of Kubernetes as a building's facilities management team with a very specific job description: make reality match the blueprint, continuously.

**The blueprint (desired state):** "There must be 3 payment-service pods running, each with 2 CPU and 4 GB RAM, on nodes labeled `region=us-east`."

**The facilities team (controllers):** Continuously walks the building (the cluster). Checks: "Are there exactly 3 payment-service pods? On the right nodes? With the right resources?" If not — fix it. Pod died? Start a new one. Wrong node? Evict and reschedule. Resource drift? Update the pod spec.

**The blueprint storage (etcd):** The single source of truth for what the desired state is. Every controller reads from etcd. When you run `kubectl apply`, you're updating the blueprint in etcd. The controllers see the change and reconcile.

**The scheduler:** A specialized part of the facilities team that decides which specific room (node) each new resident (pod) moves into, based on available space (CPU/memory), room requirements (affinity), and occupancy rules (taints/tolerations).

---

## Visual Explanation

### Kubernetes Control Plane Architecture

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture / diagram** — *Architecture* is the way the parts of a system are arranged and connected. A *diagram* here is a drawing made of text characters: boxes are programs, lines and arrows (`──▶`, `◀──`, `│`) show who talks to whom, and the arrowhead shows the direction of the request or data.

**Control plane / worker node / cluster** — The management brain, the computers doing the real work, and the whole group together. *(explained fully in "Importance" above)* In the diagram the big top box is the control plane and the lower box holds the worker nodes ("Node 1", "Node 2", ...).

**`kubectl apply` and Dashboard** — Two ways a human gives orders. `kubectl apply` is the command-line tool *(explained fully in "Intuition" above)*. A *dashboard* is a web page with buttons and tables that shows the cluster and lets you manage it with the mouse. Both simply send requests to the API server.

**API server (kube-api / kube-apiserver)** — The single front door of the cluster *(explained fully in "Importance" above)*. It checks that a request is valid and allowed, then reads or writes the cluster's records. Nothing else talks to etcd directly; everything goes through it. "kube-" is just a name prefix meaning "Kubernetes's".

**Key-value store** — The simplest kind of database: it stores a *value* under a unique *key*, like a dictionary where you look up a word (the key) to find its meaning (the value). Looking up the key `/pods/payment-1` might return everything known about that pod.
- *Analogy:* a coat-check: hand over your ticket number (key), get your coat (value).

**Distributed** — Spread across several computers rather than living on one. A *distributed* key-value store keeps copies on several machines so no single failure loses the data.

**Raft consensus / strongly consistent** — The agreement procedure that keeps etcd's copies identical, and the guarantee that every reader sees the latest write. *(Raft explained fully in "Prerequisites"; strong consistency in "Importance" above)*

**Scheduler (kube-scheduler)** — The component that chooses a node for each new pod *(explained fully in "Importance" above)*. In the diagram it "watches" for new pods and "writes `pod.spec.nodeName`".

**Watch API / "watch"** — A way to subscribe to changes instead of repeatedly asking "has anything changed?". A component says "tell me whenever pods change", and the API server pushes each change down an open connection as soon as it happens.
- *Analogy:* signing up for text alerts instead of calling the shop every hour.

**`pod.spec.nodeName`** — A *dotted path*: a way of naming one setting inside nested records by listing the enclosing groups from the outside in, separated by dots. It reads "the `nodeName` field, inside the `spec` (specification) part, of a `pod` object". When the scheduler fills this in, the pod is officially assigned to that node.

**Controller Manager (kube-controller-manager)** — The one program that runs many controllers *(explained fully in "Learning Objectives" above)*, each handling one kind of object.

**ReplicaSet / Deployment** — Object kinds that keep N copies alive and manage upgrades. *(explained fully in "Mental Model" above)*

**StatefulSet** — An object kind for programs that must remember things on disk (like databases), giving each copy a fixed name and its own storage. *(covered in detail in "StatefulSets — For Stateful Workloads" below)*

**Job / CronJob** — A *Job* runs a task to completion once (for example, process today's data) and then stops. A *CronJob* runs a Job again and again on a schedule (for example every night at 2 a.m.). "Cron" is the traditional name of the scheduling tool on Unix-like computers.

**Reconciliation loops** — The compare-and-fix cycles run by each controller *(explained fully in "Learning Objectives" above)*.

**Worker node components — kubelet, kube-proxy, container runtime** — The three programs on every worker node:
- **kubelet** — The node's local manager. It watches the API server for pods assigned to its node, tells the container runtime to start them, checks their health, and reports back. It is the control plane's "hands" on each machine.
- **kube-proxy** — A helper that sets up the network rules on the node so that traffic sent to a Service address reaches the right pods *(Services explained in "4. Kubernetes Networking" below)*.
- **Container runtime** — The low-level program (for example containerd) that actually starts, stops, and isolates containers.

**Failure modes (the list under the diagram)** — Each line describes what happens when one piece breaks. Terms inside:
- **Serve writes / reads** — A *write* changes stored data; a *read* only looks at it. etcd down means no changes can be saved.
- **Cache** — A copy kept nearby for speed *(explained fully in "Importance" above)*. The API server keeps recent data in memory, so reads may still work when etcd is gone — but the data may slightly lag.
- **Pending state** — A new pod waiting for a node *(explained fully in "Learning Objectives" above)*. With the scheduler down, new pods stay Pending, but pods already running are unaffected.
- **Local state** — Information a program keeps on its own machine. The kubelet remembers what to run, so existing pods keep running even if the whole control plane vanishes.
- **Node unhealthy timeout (~5 min)** — The control plane waits about five minutes after a node stops reporting before declaring it dead and replacing its pods. The `~` means "approximately".
- **No reconciliation** — If the controller manager is down, nobody fixes differences, so dead pods are not replaced.

</details>

```
                    ┌────────────────────────────────────────────────────┐
                    │               Control Plane                         │
                    │                                                    │
  kubectl apply ──▶ │  ┌──────────────┐   ┌────────────────────────┐   │
                    │  │  API Server  │──▶│         etcd           │   │
  Dashboard ──────▶ │  │  (kube-api)  │◀──│  (distributed KV,     │   │
                    │  └──────┬───────┘   │   Raft consensus,     │   │
                    │         │           │   strongly consistent) │   │
                    │  ┌──────┴───────┐   └────────────────────────┘   │
                    │  │  Scheduler   │  Watch API → make decisions     │
                    │  │(kube-sched.) │  Writes pod.spec.nodeName       │
                    │  └──────────────┘                                 │
                    │  ┌──────────────┐                                 │
                    │  │  Controller  │  Reconciliation loops:           │
                    │  │  Manager     │  ReplicaSet, Deployment,         │
                    │  │  (kube-ctrl) │  StatefulSet, Job, CronJob...    │
                    │  └──────────────┘                                 │
                    └────────────────────────────────────────────────────┘
                                        │ watches + acts on objects
                    ┌───────────────────┼─────────────────────────────┐
                    │    Worker Nodes   │                             │
                    │  ┌────────────┐  │  ┌────────────┐             │
                    │  │  Node 1    │  │  │  Node 2    │   ...       │
                    │  │  kubelet   │◀─┘  │  kubelet   │             │
                    │  │  (watches  │     │  (watches  │             │
                    │  │  API svr)  │     │  API svr)  │             │
                    │  │  kube-proxy│     │  kube-proxy│             │
                    │  │  container │     │  container │             │
                    │  │  runtime   │     │  runtime   │             │
                    │  └────────────┘     └────────────┘             │
                    └─────────────────────────────────────────────────┘

Failure modes:
  etcd down:        API server cannot serve writes. Reads may work from cache.
                    Scheduler and controllers cannot update desired state.
                    Running pods continue (kubelet doesn't need API server for running pods)
  
  API server down:  kubectl commands fail. No new pods scheduled.
                    Running pods continue (same as above — kubelet local state)
  
  Scheduler down:   New pods stay in Pending state (not scheduled to any node)
                    Running pods unaffected
  
  Controller mgr:   No reconciliation. Dead pods not replaced. Deployments stalled.
                    Running pods unaffected
  
  Worker node down: Pods on that node fail. Controller manager sees pod count drops.
                    New pods scheduled on remaining nodes (after node unhealthy timeout ~5 min)
```

### The Reconciliation Loop

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Reconciliation loop** — The never-ending observe, compare, act cycle *(explained fully in "Learning Objectives" above)*. This block walks through one concrete lap of the loop.

**Replicas / `spec.replicas = 3`** — A *replica* is one identical copy of a program. `spec.replicas` is the dotted-path name *(explained fully in "Kubernetes Control Plane Architecture" above)* of the field where you write how many copies you want. The `=` here just means "is set to".

**Selector / `app=payment-service`** — A *selector* is a filter that picks out objects by their labels *(labels explained fully in "Intuition" above)*. `app=payment-service` means "every pod whose `app` label equals `payment-service`". This is how a ReplicaSet knows which pods are "its" pods.

**Delta** — The difference between two numbers. Here: desired (3) minus actual (2) = 1 pod missing. The Greek letter Δ is used in maths for "difference".

**Create pod via API server** — Controllers never start programs themselves. They write a record "this pod should exist" through the API server; other components react to that record.

**Pod phase (`status.phase`) / Pending / Running** — Every pod has a `status`, and its `phase` is the headline summary: *Pending* (accepted, not yet running), *Running* (at least one container is running), and later *Succeeded* or *Failed*.

**Image pull** — Downloading a container's packaged files (the *image*) from a storage service called a *registry* onto the node so the container can be started.

**Pod conditions / `Ready=True`** — Extra yes/no facts about a pod. The `Ready` condition says "this pod passes its readiness check and may receive traffic". `status.conditions[Ready]=True` is a dotted path *(see above)* where square brackets pick one entry from a list.

**Watches, "step" arrows (`→`)** — Each `→` in the walkthrough means "which causes the next thing". The scheduler and kubelet each *watch* the API server *(explained fully in "Kubernetes Control Plane Architecture" above)*, so they react as soon as the record changes.

**`←`** — An arrow pointing back at a note, here simply "this is what we found".

**~15 seconds** — The approximate interval between laps of this loop. Shorter intervals notice problems sooner but cost more work.

**Self-heal** — Fixing yourself automatically *(explained fully in "Mental Model" above)*. If a pod is deleted externally, the next lap sees 2 of 3 and creates a new one.

**Externally deleted** — Removed by someone or something other than the controller (a person, a crash, a failed node). The controller does not care why the pod vanished, only that the count is wrong.

</details>

```
ReplicaSet Controller reconciliation loop (runs every ~15 seconds):

  DESIRED: spec.replicas = 3, selector: app=payment-service
  ACTUAL:  List pods matching selector: [pod-1, pod-2]  ← only 2 pods!
  DELTA:   desired(3) - actual(2) = 1 pod needed

  Action: Create pod-3 via API server
    → API server writes pod to etcd (status.phase=Pending)
    → Scheduler watches for Pending pods → selects node → updates pod.spec.nodeName
    → kubelet on selected node watches API server → sees pod assigned to it → pulls image → starts container
    → kubelet updates pod status → status.phase=Running, status.conditions[Ready]=True
    → ReplicaSet controller: next reconcile sees 3 Running pods → no action needed

  This loop runs continuously, forever. Even if nothing changed: it checks.
  If the pod is deleted externally: next loop creates a replacement.
  This is why Kubernetes self-heals: the reconciliation loop.
```

---

## Core Concepts

### 1. etcd — The Foundation

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**etcd** — The cluster's reliable key-value database / filing cabinet *(explained fully in "Importance" and "Kubernetes Control Plane Architecture" above)*. Everything you create — pods, Services, Deployments — is stored in it as records.

**Kubernetes objects: pods, services, deployments, secrets, configmaps** — Each "thing" you can describe to Kubernetes is called an *object*. Besides pods, Services, and Deployments *(explained above)*:
- **Secret** — An object holding sensitive data such as passwords or API keys.
- **ConfigMap** — An object holding ordinary settings (like a web address or a feature switch) kept separate from the program so you can change them without rebuilding it.

**Linearizability** — The strictest consistency guarantee: operations seem to happen in one agreed order and reads always return the latest completed write. *(explained fully in "Importance" above)*

**Consensus / quorum** — *Consensus* is agreement among computers *(explained in "Prerequisites" above)*. A *quorum* is the minimum number of members that must agree for a decision to count — a majority.
- *Formula `≥ (N/2)+1 of N`:* N is the number of members, `/` means divide (engineers drop any remainder, so 3/2 = 1), and `≥` means "greater than or equal to". For 3 members the quorum is 1 + 1 = 2. For 5 members it is 2 + 1 = 3.
- *Why it matters:* a majority means two separate groups can never both think they are in charge.

**Tolerates N failures** — The cluster still works if N members die. With 3 members and a quorum of 2, one can fail. With 5 members and a quorum of 3, two can fail. Adding a 4th member to a 3-member group would not help: the quorum becomes 3, so you still tolerate only 1 failure.

**Dedicated fast SSD / NVMe** — A *disk* is where data is stored permanently. An *SSD (Solid State Drive)* stores data on chips and is far faster than an old spinning disk. *NVMe* is an even faster way of connecting an SSD to the computer. *Dedicated* means used by etcd alone, not shared.
- *Why it matters:* etcd must write each change to disk before confirming it, so slow disks make the entire cluster slow.

**Latency / ms / RTT** — *Latency* is the delay before something happens. A *millisecond (ms)* is one thousandth of a second (0.001 s). *RTT (round-trip time)* is the time for a message to go to another computer and the reply to come back. "< 10ms RTT within DC" means: under ten thousandths of a second between etcd machines in the same data centre. (*DC* = data centre, a building full of servers.)

**HA (High Availability)** — Designed so that the service keeps working despite failures, usually by having spare copies.

**Master nodes** — An older name for the machines that run the control plane. Newer text says "control-plane nodes". Keeping them separate from worker nodes means a greedy workload cannot starve etcd.

**Storage quota / `--quota-backend-bytes=8589934592`** — A *quota* is a cap on usage. etcd refuses to store more than this amount. The leading `--` marks a *command-line flag* (an option typed after the program's name to change its behaviour). The number is in *bytes*; 8,589,934,592 bytes = 8 × 1,024 × 1,024 × 1,024 = 8 GB (a *GB*, gigabyte, is about a billion bytes). The default of 2 GB is small for big clusters.

**RAM** — Fast working memory *(explained fully in "Intuition" above)*. etcd keeps hot data in RAM, hence the 8 GB recommendation.

**`etcdctl`** — The command-line tool for talking to etcd directly.
- `etcdctl endpoint health --cluster` — asks every etcd member "are you healthy?". An *endpoint* is one network address where a service answers; `endpoint` is the sub-command (the action), and `--cluster` makes it check all members, not just one.
- `etcdctl endpoint status --cluster --write-out=table` — shows details for each member; `--write-out=table` formats the output as a table.
- **Leader / raft term / raft index** — In Raft, one member is the *leader* that accepts all writes. The *term* is a counter that goes up each time a new leader is elected (like "reign number"). The *index* is the position of the latest entry in the log of changes; it only goes up.
- **DB size** — How much space etcd's database file occupies.

**`#` comment lines** — In shell and configuration text, a line starting with `#` is a note for humans; the computer ignores it.

**MVCC (Multi-Version Concurrency Control)** — A database technique that keeps *old versions* of each record instead of overwriting them, so readers see a consistent picture while writers make changes. Every change creates a new numbered version (a *revision*).
- *Analogy:* a document with full edit history — you can open any past version.
- The chapter mentions **PostgreSQL**, a very popular free database that also uses MVCC, as a familiar comparison.

**Compaction** — Cleaning out old versions that nobody needs any more so the database does not grow forever. Without it, etcd eventually fills up its quota and refuses writes.
- *Flags:* `--etcd-compaction-interval=5m` (`5m` = five minutes: compact that often) and `--etcd-count-compaction-revision=1000` (keep the last 1,000 revisions). These are options given to `kube-apiserver`.

**Alert** — An automatic notification (to a pager or chat) sent when a measured number crosses a threshold, such as "etcd database larger than 6 GB".

**Watch / watch mechanism** — Subscribing to changes instead of constantly asking *(explained fully in "Kubernetes Control Plane Architecture" above)*. The text shows how controllers use it.

**HTTP request `GET /api/v1/pods?watch=true&resourceVersion=12345`** — HTTP is the standard language of the web. `GET` means "fetch". `/api/v1/pods` is the *path* (the address of the list of pods). Everything after `?` is a *query string* of options joined with `&`: `watch=true` means "keep the connection open and stream me changes" and `resourceVersion=12345` means "starting from revision number 12345".

**Server-sent events / stream** — A way for a server to keep a connection open and push a continuous *stream* of small messages. Here the messages are `ADDED` (an object was created), `MODIFIED` (it changed), and `DELETED` (it was removed), each followed by the object.

**`resourceVersion`** — The revision number *(MVCC, above)* of an object. Each write increases it. A watcher that gets disconnected can resume from the last number it saw and not miss anything.

**Watchers** — The programs that subscribe: the ReplicaSet and Deployment controllers, the kubelets, the HPA, and the scheduler. Each reacts when something relevant changes. They watch the API server, not etcd directly, so that etcd is protected from thousands of connections.

</details>

etcd is a strongly consistent, distributed key-value store based on the Raft consensus protocol (Chapter 8). Every Kubernetes object (pods, services, deployments, secrets, configmaps) is stored in etcd.

```
etcd guarantees:
  - Linearizability: reads and writes are ordered. A write that succeeds is visible
    to all subsequent reads on any node.
  - Consensus: writes require quorum (≥ (N/2)+1 of N nodes).
    3-node etcd: requires 2 of 3. Tolerates 1 failure.
    5-node etcd: requires 3 of 5. Tolerates 2 failures.

etcd cluster requirements:
  - Dedicated fast SSD (NVMe preferred) — etcd is latency-sensitive
  - Low network latency between etcd nodes (< 10ms RTT within DC)
  - Separate from worker nodes (dedicated "master" nodes)
  - 3 nodes for production (HA), 5 for high-value clusters
  
etcd sizing guidelines:
  Storage: default quota 2 GB (low!). Set: --quota-backend-bytes=8589934592 (8 GB)
  Memory: 8 GB RAM recommended for etcd nodes
  
etcd health commands:
  etcdctl endpoint health --cluster
  etcdctl endpoint status --cluster --write-out=table
  # Shows: endpoint, ID, version, DB size, is leader, raft term, raft index
  
etcd compaction (required for long-running clusters):
  etcd keeps every revision of every key (MVCC — like PostgreSQL).
  Without compaction: etcd DB grows without bound.
  Kubernetes compacts automatically: kube-apiserver flag:
    --etcd-compaction-interval=5m  (compact every 5 minutes)
    --etcd-count-compaction-revision=1000  (keep last 1000 revisions)
  
  Alert: etcd DB size > 6 GB → compact immediately or etcd will hit quota and reject writes
```

**etcd watch mechanism — how controllers work:**
```
All Kubernetes controllers watch the API server (not etcd directly):
  Watch request: GET /api/v1/pods?watch=true&resourceVersion=12345
  
  Server-sent events stream:
    ADDED: {pod-1 created}
    MODIFIED: {pod-1 status changed to Running}
    DELETED: {pod-2 deleted}
  
  The API server maintains watch connections and streams events to all watchers.
  Watchers: ReplicaSet controller, Deployment controller, kubelet, HPA, kube-scheduler...
  
  resourceVersion: etcd MVCC version number. Each write increments it.
  Watch from resourceVersion: re-establishes watch from a specific point (handles disconnection).
```

### 2. The Scheduler — Pod Placement

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Scheduler / Pending pod** — The component that picks a node for a pod *(explained fully in "Importance" and "Learning Objectives" above)*.

**Pipeline** — A series of steps where each step's output feeds the next, like a factory line. The scheduler's pipeline: filter, then score, then bind.

**Filtering / hard constraint** — A *constraint* is a rule. A *hard* constraint must be satisfied or the node is thrown out completely. Filtering removes every node that breaks any hard rule.

**Scoring / soft constraint** — Each surviving node gets points for how well it matches *preferences*. A *soft* constraint is only a preference: breaking it lowers the score but does not exclude the node. The highest score wins.

**Binding** — Recording the decision by writing the chosen node's name into the pod (`pod.spec.nodeName`). The pod is then "scheduled". *(dotted path explained fully in "Kubernetes Control Plane Architecture" above)*

**Labels and `nodeSelector`** — *Labels* are `key=value` tags on objects *(explained fully in "Intuition" above)*. A `nodeSelector` is the simplest placement rule: "only nodes carrying exactly these labels".

**Node affinity** — A richer version of `nodeSelector`. It can be *required* (hard) or *preferred* (soft) and supports operators like `In` (value is one of a list), `NotIn` (value is not in the list), and `Exists` (the label is present at all). *(affinity basics in "Learning Objectives" above)*

**Taints / tolerations** — "Keep out unless you accept this mark." *(explained fully in "Learning Objectives" above)*

**Allocatable / resource fit** — `node.allocatable.cpu` is the amount of CPU on a node that pods may use (total minus what the operating system and Kubernetes themselves need). "Resource fit" means the pod's request is no larger than what is still free (`>=` reads "is at least"). `pod.requests.cpu` is the dotted path *(see above)* for the pod's CPU request *(requests explained in "Learning Objectives" above)*.

**Pod anti-affinity** — Rules to spread pods apart *(basics in "Learning Objectives")*.

**Volume / PVC (PersistentVolumeClaim) / zone** — A *volume* is storage attached to a pod. Ordinary pod storage disappears when the pod dies; a *PersistentVolumeClaim* is a pod's request for durable storage that survives restarts ("I need 100 GB that stays"). A *zone* (availability zone) is one separate data-centre building within a region, with its own power and network, so that one zone failing does not take down the others. A disk usually lives in a single zone, so a pod needing it can only go to nodes in that zone — *volume affinity*.

**Bin-packing / "least requested" / "most requested"** — *Bin-packing* means fitting items into as few boxes as possible. "Most requested" scoring packs pods tightly onto few nodes (cheaper, fewer machines needed). "Least requested" does the opposite: it prefers emptier nodes, spreading pods out (safer).

**Image locality** — Preferring a node that has already downloaded the container image, so the pod starts faster *(image explained fully in "Learning Objectives" above)*.

**Topology spread** — Balancing pods evenly across failure domains (zones or nodes). *Topology* means the physical layout (which rack, which zone).

**YAML syntax recap** — Indentation shows nesting; a line starting with `-` is one item in a list; `key: value` is a setting; `#` starts a comment. *(YAML explained fully in "Intuition" above)* `[ "a", "b" ]` is a short-hand list on one line.

**`affinity`, `nodeAffinity`, `podAntiAffinity`** — Top-level YAML keys that group the placement rules of that type.

**`requiredDuringSchedulingIgnoredDuringExecution`** — A famously long name that means: this rule is a *hard* requirement at the moment the pod is placed ("required during scheduling"), but if node labels change *later* while the pod is running, the pod is not thrown out ("ignored during execution").
**`preferredDuringSchedulingIgnoredDuringExecution`** — Same, but it is only a *soft* preference, scored by `weight`.

**`nodeSelectorTerms` / `matchExpressions` / `key` / `operator` / `values`** — The pieces of a label test: *key* is the label's name, *operator* is the comparison (`In`, `NotIn`, …) and *values* is the list to compare against. `matchExpressions` is a list of such tests.

**`weight: 100`** — How strongly a soft preference counts when scoring (1 to 100). Higher means more influence.

**Spot instance (`gke-spot`)** — A rented cloud computer sold at a big discount (70-90 percent cheaper) because the cloud provider may take it back at short notice. `cloud.google.com/gke-spot: "true"` is the label GKE (Google's managed Kubernetes) puts on such nodes. The example says `NotIn ["true"]`, meaning "never schedule on spot nodes".

**`topology.kubernetes.io/zone`** — A standard label every node gets, naming its zone, e.g. `us-east1-b`.

**`labelSelector` / `matchLabels` / `topologyKey` / `podAffinityTerm`** — Parts of pod (anti-)affinity: `labelSelector` + `matchLabels` choose *which other pods* the rule is about (`app: payment-service`); `topologyKey` says *what counts as "together"* (same zone, same node); `podAffinityTerm` wraps that rule so it can be given a weight.

**"Third pod stays Pending"** — With 2 zones and a hard rule "no two copies in one zone", the third copy has no legal place, so it waits forever.

**TopologySpreadConstraint** — A newer, cleaner way to say "spread evenly".
- **`maxSkew: 1`** — *Skew* is the difference in pod count between the fullest and emptiest zone. `maxSkew: 1` allows at most 1 pod difference (3 in zone A and 2 in zone B is fine; 4 and 2 is not).
- **`whenUnsatisfiable: DoNotSchedule` or `ScheduleAnyway`** — What to do if the rule cannot be met: refuse (hard) or go ahead anyway (soft).

**Taint command: `kubectl taint nodes gpu-node-1 nvidia.com/gpu=present:NoSchedule`** — Reading left to right: `kubectl` the tool; `taint` the action; `nodes gpu-node-1` the target node; `nvidia.com/gpu=present` is a `key=value` mark; `:NoSchedule` is the *effect*:
- **`NoSchedule`** — new pods without a matching toleration are not placed here.
- **`PreferNoSchedule`** — the scheduler tries to avoid the node but may use it.
- **`NoExecute`** — also kicks off pods that are already running there without a toleration.
- **GPU (Graphics Processing Unit)** — A chip originally for drawing graphics, now widely used for artificial-intelligence work because it does many calculations at once. GPU nodes are expensive, so they are reserved with a taint.

**Toleration fields: `key`, `operator: "Equal"`, `value`, `effect`** — They must match the taint: `Equal` means the value has to match exactly.

</details>

The scheduler's job: for each new Pending pod, choose a node. The scheduler runs a pipeline of filters and scoring.

**Scheduling pipeline:**

```
1. Filtering (hard constraints — eliminate invalid nodes):
   NodeSelector: pod.spec.nodeSelector must match node labels
   NodeAffinity: more expressive (required/preferred, In/NotIn/Exists...)
   Taints/Tolerations: node taints must be tolerated by the pod
   Resource fit: node.allocatable.cpu >= pod.requests.cpu and memory
   Pod affinity/anti-affinity: co-location or separation constraints
   Volume affinity: pod needs a PVC in zone us-east-1b → only nodes in that zone pass
   
2. Scoring (soft constraints — rank valid nodes):
   Least requested: prefer nodes with more free resources (spread pods)
   Most requested: pack pods tightly (for bin-packing efficiency)
   Node affinity: higher score for preferred node affinities
   Image locality: prefer nodes that already have the container image (faster start)
   Topology spread: balance pods across zones/nodes (even distribution)
   
3. Binding: scheduler writes pod.spec.nodeName to the API server → pod is "scheduled"
```

**NodeAffinity (prefer us-east nodes, require not-spot):**
```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:  # hard requirement
      nodeSelectorTerms:
        - matchExpressions:
            - key: cloud.google.com/gke-spot
              operator: NotIn
              values: ["true"]     # never schedule on spot instances
    preferredDuringSchedulingIgnoredDuringExecution:  # soft preference
      - weight: 100
        preference:
          matchExpressions:
            - key: topology.kubernetes.io/zone
              operator: In
              values: ["us-east1-b", "us-east1-c"]  # prefer specific zones
```

**Pod Anti-Affinity (spread replicas across zones):**
```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: payment-service
        topologyKey: topology.kubernetes.io/zone
        # Hard requirement: no two payment-service pods in the same zone
        # If only 2 zones exist and 3 replicas needed: third pod stays Pending!
    
    # Better — soft anti-affinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: payment-service
          topologyKey: topology.kubernetes.io/zone
          # Prefer different zones, but allow same zone if no alternative
```

**TopologySpreadConstraint (preferred over podAntiAffinity for even distribution):**
```yaml
topologySpreadConstraints:
  - maxSkew: 1                          # max difference in pod count between zones
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule    # or ScheduleAnyway (soft)
    labelSelector:
      matchLabels:
        app: payment-service
# Result: if zone A has 3 pods and zone B has 2, new pod goes to zone B.
# maxSkew: 1 means zones differ by at most 1 pod.
```

**Taints and Tolerations:**
```yaml
# Node taint: "only GPU pods here"
kubectl taint nodes gpu-node-1 nvidia.com/gpu=present:NoSchedule
# NoSchedule: pods without toleration not scheduled here
# PreferNoSchedule: prefer not to schedule (soft)
# NoExecute: evict existing pods without toleration (immediate)

# Pod toleration:
tolerations:
  - key: "nvidia.com/gpu"
    operator: "Equal"
    value: "present"
    effect: "NoSchedule"
    # This pod tolerates the GPU taint → can be scheduled on gpu-node-1
```

### 3. Resource Requests and Limits — The Most Misunderstood Kubernetes Concept

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Requests vs limits** — The *request* is the amount the scheduler reserves for the pod (a guaranteed minimum). The *limit* is the ceiling enforced while it runs. *(explained fully in "Learning Objectives" above)*

**Guaranteed minimum / maximum allowed** — The promise that the pod will always get at least its request, and the cap it can never exceed.

**CPU core / vCPU** — A modern processor has several independent *cores*, each able to follow instructions on its own. A *vCPU (virtual CPU)* is the unit cloud providers sell: roughly one core's (or one hardware thread's) worth of compute. "1 = 1 vCPU core" means a request of `1` is one full core.

**Millicores (`m`)** — One thousandth of a core. `500m` = 0.5 core = half a core. `100m` = a tenth of a core. This lets you describe small shares precisely.

**CPU shares** — A relative weighting the Linux kernel uses when several programs compete for CPU: a pod with twice the requested shares gets twice as much CPU time when the machine is busy.

**cgroups (control groups)** — A feature of the Linux kernel (Linux is a widespread operating system on servers) that lets the system put programs into groups and enforce limits on how much CPU, memory, and other resources each group can use. Kubernetes relies on it for requests and limits.

**Throttling** — Pausing a program briefly so it stays under its CPU limit. Result: the program is not killed, only slow.

**Throttle diagnosis metric: `container_cpu_throttled_seconds_total / container_cpu_usage_seconds_total`** — Two *metrics* *(explained fully in "Prerequisites" above)* from Prometheus. The first counts the seconds the container was paused; the second counts the seconds it used CPU. Dividing (`/`) tells you the *fraction of time spent throttled*. Names ending `_total` are *counters* — numbers that only ever go up.

**Memory units: bytes, `Mi`, `Gi`** — *Byte*: one unit of storage. `Mi` (mebibyte) = 1,024 × 1,024 = 1,048,576 bytes; `Gi` (gibibyte) = 1,024 Mi. They are close to, but not exactly the same as, MB and GB (which use 1,000s). `128Mi` is about 134 million bytes.

**OOM kill / OOMKilled / kernel** — When a container goes over its memory limit the kernel kills it, since memory (unlike CPU time) cannot simply be "slowed down". The pod's status then shows `OOMKilled`. *(explained fully in "Learning Objectives" above)*

**Restart policy / CrashLoopBackOff** — The pod's rule for what to do when its container stops; the default restarts it. If it keeps dying, Kubernetes waits longer between each retry (*back-off*) and shows `CrashLoopBackOff`. *(explained fully in "Learning Objectives" above)*

**Diagnosing with `kubectl describe pod`** — A command that prints everything known about one pod (its settings, its state, and recent *events* — the log of what happened to it). `container_oom_events_total` is a Prometheus counter of how many times containers were killed for memory.

**QoS (Quality of Service) classes** — Three labels Kubernetes assigns automatically, deciding who is sacrificed first when a node runs short:
- **Guaranteed** — requests equal limits for CPU and memory; evicted last.
- **Burstable** — requests lower than limits (or only requests); evicted second.
- **BestEffort** — no requests or limits at all; evicted first.

**Node pressure / eviction** — *Pressure* means a node is running out of something (memory, disk). To protect itself the kubelet *evicts* (removes) pods, lowest QoS first.

**Burst** — To temporarily use more than the normal amount. Burstable pods may burst above requests up to their limits if the node has spare capacity.

**Predictable performance** — Behaviour that does not vary unexpectedly. Guaranteed pods get exactly the resources they asked for.

**Expected average vs peak usage** — *Average* is typical use over time; *peak* is the highest it reaches. Setting requests at average and limits at peak (2-3× means two to three times) is the recommended compromise. `×` means "multiplied by".

**Over-reservation / reservation** — Requesting far more than you use. The scheduler treats reserved resources as taken even when idle, so nodes look full while mostly empty. *Rightsizing* means adjusting requests to match real use.

**JVM / Spring Boot / JIT** — The *JVM (Java Virtual Machine)* is the program that runs software written in Java. *Spring Boot* is a very popular toolkit for building Java web services. *Class loading* is the JVM reading the program's building blocks from disk at startup, and *JIT (Just-In-Time) compilation* is the JVM translating hot parts of the program into fast machine instructions while running. Both cost extra CPU at start-up (the text says about 4× steady-state), which is why a tight CPU limit makes these apps start slowly.

**Readiness probe failure → restart → boot loop** — If the app starts too slowly, the health checks fail, Kubernetes restarts it, and it starts slowly again: an endless *boot loop*.

**`kubectl top pod` / `container_memory_working_set_bytes`** — Commands/metrics showing actual use. *Working set* is the memory a program is genuinely using right now; it is the number the OOM killer cares about.

**Vertical Pod Autoscaler (VPA) — field by field**
- `apiVersion: autoscaling.k8s.io/v1` — which version of the Kubernetes API describes this object.
- `kind: VerticalPodAutoscaler` — the type of object.
- `metadata: name:` — the object's identity.
- `spec:` — the *specification*: what you want.
- `targetRef` — which object to watch and resize (here the Deployment `payment-service`).
- `updatePolicy.updateMode` — `Off` only recommends; `Initial` applies at pod creation; `Auto` applies by restarting pods (disruptive: users may notice). "Off first" is the safe habit.
- `resourcePolicy.containerPolicies` — per-container rules; `minAllowed` and `maxAllowed` are the floor and ceiling the VPA must stay between (`cpu: 4` = 4 cores, `memory: 8Gi`).

**VPA output: Lower Bound / Target / Upper Bound** — The `kubectl describe vpa` result: the smallest safe size, the recommended size, and the size with headroom for spikes (for example Target `cpu=350m, memory=512Mi`).

**`==` and `AND`** — `==` means "is equal to"; `AND` means both conditions must be true.

**Common mistakes list (Mistake 1-4)** — A set of examples where wrong numbers lead to starving pods, constant OOM kills, slow starts, or wasted capacity. *Starve* means a program cannot get enough of a resource and crawls.

</details>

```
requests: what the scheduler uses to place the pod. Guaranteed minimum.
limits: what the runtime enforces. Maximum allowed.

CPU:
  requests.cpu: number of CPU shares guaranteed (scheduling decision)
  limits.cpu: hard cap via Linux cgroups (CPU throttling)
  Unit: 1 = 1 vCPU core, 0.5 = 500m (millicores)
  
  What happens at limits.cpu:
    Container is throttled when it exceeds the limit.
    CPU is throttled, not killed.
    Symptom: container runs but is slow (CPU throttling)
    Diagnose: container_cpu_throttled_seconds_total / container_cpu_usage_seconds_total

Memory:
  requests.memory: minimum guaranteed (scheduling decision)
  limits.memory: hard cap via cgroups (OOM kill)
  Unit: bytes, Mi, Gi
  
  What happens at limits.memory:
    Container is OOM killed by the kernel.
    Pod status: OOMKilled
    Restart policy: usually restarts pod → CrashLoopBackOff if persistent
    Diagnose: kubectl describe pod → "OOMKilled", or container_oom_events_total
```

**The QoS classes:**
```
Guaranteed (best):
  requests.cpu == limits.cpu AND requests.memory == limits.memory
  → This pod is last to be evicted under node pressure
  → Predictable performance (no throttling surprises)
  
Burstable:
  requests < limits (or only requests, no limits)
  → Evicted before Guaranteed pods under node pressure
  → Can burst above requests up to limits
  
BestEffort (worst):
  No requests or limits set
  → First to be evicted under node pressure
  → Can use any available resources
  → NEVER use for production workloads

Production recommendation: 
  Set requests = expected average usage
  Set limits = expected peak usage (2-3× requests for bursty services)
  Use Guaranteed QoS for critical services (payment, auth)
```

**Common requests/limits mistakes:**
```
Mistake 1: requests = 0 (or not set)
  Scheduler places pod on any node regardless of available resources
  Node: may be fully utilized → pod starves for CPU → high latency
  Fix: always set requests based on profiled CPU/memory usage

Mistake 2: limits too low (e.g., limits.memory = 128Mi, actual usage = 512Mi)
  Pod repeatedly OOMKilled → CrashLoopBackOff
  Service unavailable intermittently
  Diagnose: kubectl top pod, container_memory_working_set_bytes metric

Mistake 3: limits.cpu set very low on a startup-heavy app (JVM, Spring Boot)
  JVM startup: uses 4× steady-state CPU for class loading and JIT compilation
  CPU throttled during startup → pod takes 120s to start (normally 10s)
  Readiness probe fails → pod restarted → boot loop
  Fix: higher CPU limit, or no CPU limit (memory limit without CPU limit = valid config)

Mistake 4: requests.memory too high (over-reservation)
  Each pod reserves 4 GB but uses 500 MB
  Scheduler sees: 40% of nodes "used" (by reservations)
  But actual usage: 5% → 95% of memory unused
  Effect: pods stay Pending despite physical capacity available
  Fix: rightsize requests using VPA recommendations
```

**Vertical Pod Autoscaler (VPA) for rightsizing:**
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: payment-service-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: payment-service
  updatePolicy:
    updateMode: "Off"  # Recommend only, don't auto-apply (safe for production)
    # "Auto": apply recommendations → pod restarts (disruptive)
    # "Initial": apply only at pod creation
    # "Off": only report, never apply (use for visibility first)
  resourcePolicy:
    containerPolicies:
      - containerName: payment-service
        minAllowed:
          cpu: 100m
          memory: 128Mi
        maxAllowed:
          cpu: 4
          memory: 8Gi
```

```bash
# Check VPA recommendations:
kubectl describe vpa payment-service-vpa
# Shows:
#   Lower Bound: cpu=150m, memory=256Mi (minimum safe values)
#   Target: cpu=350m, memory=512Mi (recommended for normal operation)
#   Upper Bound: cpu=1200m, memory=2Gi (allow headroom for spikes)
```

### 4. Kubernetes Networking

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**IP address** — The numeric address of a device on a network, written as four numbers separated by dots, such as `10.96.42.100`. *(explained fully in "Learning Objectives" above)* "Routable" means messages can find their way to it.

**Port** — A numbered "door" on a computer. One IP address can run many network programs; the port number says which one a message is for. `80` is the traditional port for web traffic, `8080` is a common alternative, `9090` and `9092` are just other numbers chosen by tools. Written `10.96.42.100:80` = "address, then port".
- *Analogy:* the IP address is the street address of an apartment block; the port is the apartment number.

**CIDR (Classless Inter-Domain Routing) / `10.244.0.0/16`** — A compact way to write a whole *range* of IP addresses. The number after the slash says how many of the first bits of the address stay fixed. `/16` means the first 16 bits (the first two numbers, `10.244`) are fixed, so the range is `10.244.0.0` to `10.244.255.255`: 65,536 addresses. A smaller number after the slash means a larger range.

**Cluster CIDR / pod IP** — The range of addresses reserved for pods. Each pod gets one unique address from it, and any pod can reach any other pod directly by that address.

**CNI plugin (Flannel, Calico, Cilium)** — The add-on program that builds the pod network *(CNI explained fully in "Prerequisites" above)*. Flannel is simple, Calico is routing-based and popular for policies, and Cilium is modern and very fast.

**Virtual network / bridge interface (`cni0`)** — A *virtual* network exists only in software, but behaves like a real one. A *bridge* is a software "switch" inside a node that connects all its pods together and to the node's own network; `cni0` is the name Flannel gives it.

**Hop** — One step of a message's journey from router to router. "No external network hop" means the message never leaves the machine.

**Overlay network / VXLAN / UDP / encapsulation** — An *overlay* is a virtual network built on top of the real one. *Encapsulation* wraps each pod-to-pod message inside an ordinary message between the two nodes, like putting a letter inside another envelope addressed to the other building. *VXLAN* is a standard way to do that wrapping, and *UDP* is a simple, fast network messaging method (it sends without waiting for confirmations). Pro: works anywhere. Con: wrapping costs a little speed.

**Underlay / BGP / direct routing** — The opposite approach: let the real network learn where each pod range lives so no wrapping is needed. *BGP (Border Gateway Protocol)* is the protocol routers use to tell each other which addresses are reachable through them (it is how the whole Internet is stitched together). Faster than an overlay.

**eBPF / XDP / kernel / iptables** — The *kernel* is the core of the operating system *(explained fully in "Why This Matters" above)*. *eBPF* lets small, safe programs run inside the kernel to inspect and steer network traffic extremely quickly. *XDP* is the earliest hook point for packets. *iptables* is the older, rule-list-based Linux packet filter: it checks each packet against a long list one rule at a time, which gets slow when the list is huge. "Bypasses iptables" means Cilium skips that list entirely.

**Service / ClusterIP / virtual IP** — Pods are replaced often and each new pod has a new address. A *Service* is a stable front address *(explained fully in "Learning Objectives" above)*. Its address is the *ClusterIP* and is called *virtual* because no computer owns it; the system just rewrites traffic aimed at it.

**Selector / `app=payment-service`** — The label filter that decides which pods a Service forwards to *(explained fully in "The Reconciliation Loop" above)*.

**`port: 80 → targetPort: 8080`** — Clients call the Service on port 80; the Service forwards to port 8080 inside the pod where the program actually listens.

**Load balancing** — Spreading requests across several pods. *(load balancer explained fully in "Prerequisites" above)* Here it is random choice.

**Endpoints** — The list of the current pod IPs that match a Service's selector. It updates automatically as pods come and go.

**kube-proxy** — The per-node helper that watches Services and Endpoints and writes the matching network rules *(explained fully in "Kubernetes Control Plane Architecture" above)*.

**PREROUTING / DNAT** — *PREROUTING* is the stage in the Linux packet filter that looks at packets as they arrive, before deciding where to send them. *DNAT (Destination Network Address Translation)* rewrites the destination address of a packet. Rule read aloud: "if the destination is `10.96.42.100:80`, rewrite it to a randomly chosen pod's `IP:8080`."

**"10-100× fewer kernel operations"** — With eBPF a single lookup replaces walking a long rule list. `×` means "times": 10 to 100 times less work per packet, hence lower latency *(latency explained fully in "1. etcd — The Foundation" above)*.

**Service types**
- **ClusterIP** — reachable only inside the cluster (default).
- **NodePort** — opens the same high-numbered port (e.g. 31080) on *every* node's address, so outside users can use `<node-ip>:31080`.
- **LoadBalancer** — asks the cloud provider to create a real load balancer (for example AWS NLB, a *Network Load Balancer* from Amazon Web Services, or the Google Cloud one) that forwards to the nodes.
- **ExternalName** — makes a Service name an alias (a **CNAME**, "canonical name" DNS record) for an outside name, with no traffic proxying.
- **Headless (`ClusterIP: None`)** — no virtual address; DNS returns the pods' own addresses directly, useful when you need to reach a *specific* pod.

**StatefulSet / service discovery** — An object kind giving pods fixed names and storage *(introduced in "Kubernetes Control Plane Architecture"; detailed in "StatefulSets — For Stateful Workloads" below)*. *Service discovery* is how programs find each other's addresses automatically, here through DNS.

**CoreDNS** — The DNS server program inside every Kubernetes cluster. It answers "what is the IP of `payment-service`?" *(DNS explained fully in "Prerequisites" above)*.

**`/etc/resolv.conf`** — A small file on a Linux machine telling it which DNS server to ask (`nameserver 10.96.0.10`) and which name endings to try (`search ...`).

**Search domains / namespace / FQDN** — A *namespace* is a named partition of a cluster, like folders on a disk, used to separate teams or environments (`production`, `orders`). A *search domain* is a suffix the computer automatically adds when you type a short name. An *FQDN (Fully Qualified Domain Name)* is the complete, unambiguous name: `payment-service.production.svc.cluster.local` (service name, namespace, `svc` = Services area, `cluster.local` = the cluster's default domain). That is why a short name only works from the same namespace.
- *Analogy:* "Dave" works inside your own office; from another city you need "Dave Smith, Sales, London office".

**Stable pod DNS (`db-0.postgres...`)** — Each StatefulSet pod keeps its own fixed DNS name even after restarts, crucial for databases that need to find their peers.

**Ingress** — An object that defines how outside HTTP(S) requests are routed into Services. *HTTP* is the language of the web; *HTTPS* is the encrypted version. It needs an **Ingress controller** (nginx-ingress, Traefik, HAProxy, AWS ALB) — the real program that does the routing; names of popular choices.
- YAML fields: `host: api.example.com` (which website name), `paths` with `path: /orders` and `pathType: Prefix` (anything *starting with* `/orders`), `backend.service` (where to send it), `tls` (encryption setup with a `secretName` pointing at the stored certificate). *TLS* is the encryption that makes HTTPS secure.

**Gateway API** — The newer, more flexible replacement for Ingress with three roles: **GatewayClass** (the kind of infrastructure), **Gateway** (the network entry point), **HTTPRoute** (the application-level rules). Supports *traffic splitting* (send 10 percent of requests to a new version), *header matching* (route by extra details inside a request), and *cross-namespace routing*. Supported by tools such as **Istio**, **Linkerd** (service meshes), **nginx**, **Cilium**, and **Contour**.

</details>

**Pod Networking (CNI — Container Network Interface):**
```
Each pod gets a unique IP address from the cluster CIDR (e.g., 10.244.0.0/16).
Pod IPs are routable within the cluster (any pod can reach any other pod by IP).

How it works:
  1. CNI plugin (Flannel, Calico, Cilium, etc.) creates a virtual network.
  2. Each node: a bridge interface (cni0 in Flannel) connects pod network to node network.
  3. Pod-to-pod on same node: via the bridge (no external network hop).
  4. Pod-to-pod cross-node: via node routing (each node routes to pod CIDR of other nodes).
     Flannel: UDP/VXLAN encapsulation (overlay network)
     Calico: BGP routing (underlay — direct routing, no encapsulation, faster)
     Cilium: eBPF XDP (kernel-level, fastest — bypasses iptables entirely)
```

**Service — Stable Virtual IP:**
```
Problem: Pod IPs change (pod is replaced → new IP).
Solution: Service = stable virtual IP (ClusterIP) that load-balances to matching pods.

ClusterIP Service:
  Selector: app=payment-service
  ClusterIP: 10.96.42.100 (stable, doesn't change)
  Port: 80 → targetPort: 8080
  
  How it works (with kube-proxy):
    kube-proxy on each node: watches Services and Endpoints
    When pods change: kube-proxy updates iptables rules
    iptables rules: PREROUTING → if dest=10.96.42.100:80 → DNAT to random pod IP:8080
    
  With Cilium (eBPF):
    No iptables (removed entirely)
    eBPF map: lookup ClusterIP → get pod IP → forward directly
    10-100× fewer kernel operations → lower latency

Service types:
  ClusterIP: internal only (default)
  NodePort: exposed on every node's IP on a specific port (e.g., :31080)
            → external traffic via <node-ip>:31080 → Service → pod
  LoadBalancer: provisions cloud load balancer (AWS NLB, GCP LB)
                → external traffic → cloud LB → NodePort → pod
  ExternalName: DNS CNAME to external service (no proxy)
  Headless (ClusterIP: None): returns pod IPs directly (for StatefulSets, DNS-based discovery)
```

**DNS in Kubernetes (CoreDNS):**
```
Every pod gets /etc/resolv.conf pointing to CoreDNS:
  nameserver: 10.96.0.10  (CoreDNS ClusterIP)
  search: production.svc.cluster.local svc.cluster.local cluster.local

Fully qualified DNS for a Service:
  <service-name>.<namespace>.svc.cluster.local
  payment-service.production.svc.cluster.local

Short names work due to search domains:
  Calling "payment-service" from a pod in "production" namespace:
  → resolves as payment-service.production.svc.cluster.local ✅
  
  Calling "payment-service" from a pod in "orders" namespace:
  → resolves as payment-service.orders.svc.cluster.local → NOT FOUND
  → must use payment-service.production.svc.cluster.local (FQDN)

StatefulSet pod DNS (each pod has a stable DNS name):
  <pod-name>.<service-name>.<namespace>.svc.cluster.local
  db-0.postgres.production.svc.cluster.local
  db-1.postgres.production.svc.cluster.local
  (These are stable even when pods restart — crucial for stateful systems)
```

**Ingress and Gateway API:**
```
Ingress (older, being replaced by Gateway API):
  Exposes HTTP(S) routes outside the cluster.
  Requires an Ingress controller (nginx-ingress, Traefik, HAProxy, AWS ALB Ingress, etc.)
  
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  spec:
    rules:
      - host: api.example.com
        http:
          paths:
            - path: /orders
              pathType: Prefix
              backend:
                service:
                  name: order-service
                  port: 80
            - path: /payments
              pathType: Prefix
              backend:
                service:
                  name: payment-service
                  port: 80
    tls:
      - hosts: [api.example.com]
        secretName: tls-secret

Gateway API (newer standard, more expressive):
  Separate roles: GatewayClass (infrastructure), Gateway (network endpoint),
                  HTTPRoute (application routing)
  Supports: advanced traffic splitting, header matching, cross-namespace routing
  Supported by: Istio, Linkerd, nginx, Cilium, Contour, and more
```

### 5. Rolling Deployments and Zero-Downtime Strategies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Zero-downtime deployment / rolling update** — Releasing a new version without any period of unavailability *(explained fully in "Learning Objectives" above)*, by replacing pods gradually.

**`spec`, `replicas`, `strategy`, `type: RollingUpdate`** — YAML keys of a Deployment: how many copies, and the upgrade method. `RollingUpdate` is the gradual method (the alternative `Recreate` stops everything first).

**`maxUnavailable` / `maxSurge`** — The two dials of a rolling update. *`maxUnavailable: 1`* means at most one pod may be missing (not available) at any moment. *`maxSurge: 1`* means at most one *extra* pod above the desired count may exist temporarily. With 5 replicas this allows 4 to 6 pods during the update.
- *Analogy:* swapping tyres while driving slowly: you may keep one spare on the car (surge) and run on one fewer (unavailable).

**v1 / v2** — Old and new versions of the program.

**Available vs Ready** — A *Ready* pod passes its readiness check. An *Available* pod has been Ready for a minimum time (see `minReadySeconds`).

**`minReadySeconds: 30`** — How long a new pod must stay Ready, without crashing, before Kubernetes counts it as available and removes an old pod. It catches pods that pass the check once during start-up and then fail ("transient" means short-lived).

**Probe (health check)** — A recurring test Kubernetes runs against a container. Two kinds:
- **readinessProbe** — "Can you take traffic right now?" Fail means: remove from the Service's list of destinations (Endpoints), but do *not* restart.
- **livenessProbe** — "Are you alive, or stuck?" Fail enough times means: *restart* the container.

**`httpGet` / `path` / `port`** — The probe sends an HTTP GET request to the given path and port; a success status code means pass. `/actuator/health/readiness` is a standard health path provided by Spring Boot *(Spring Boot explained fully in "3. Resource Requests and Limits" above)*.

**Probe timing keys** — `initialDelaySeconds` (wait before the first check, here for JVM start-up), `periodSeconds` (how often), `failureThreshold` (how many failures in a row mean "fail"; 3 failures every 5 seconds = 15 seconds), `successThreshold` (successes needed to recover) and `timeoutSeconds` (how long to wait for a reply).

**Dependency / load balancer / "serve requests and return errors gracefully"** — A *dependency* is another system your program needs (a database, Stripe). If readiness reflected every dependency, one outside outage would make *all* pods not-ready and cause a self-inflicted total outage. *Graceful* means failing in a controlled, clearly signalled way. **Stripe** is a company providing online card payments.

**Deadlock** — A bug where parts of a program wait on each other forever, so it is "alive" but does nothing. Liveness probes exist to catch this.

**Pod Disruption Budget (PDB)** — The "never fewer than N" rule *(explained fully in "Learning Objectives" above)*.
- `apiVersion: policy/v1`, `kind: PodDisruptionBudget`, `selector.matchLabels` — which pods it protects.
- `minAvailable: 2` — at least 2 must remain; `maxUnavailable: 1` — at most 1 may be down. "OR" means choose one of the two.

**Voluntary vs involuntary disruption** — *Voluntary*: planned actions that Kubernetes can refuse or delay: a *node drain* (`kubectl drain` politely evicts all pods from a node before maintenance), autoscaler scale-down, node upgrades. *Involuntary*: unplanned events like hardware failure or a crash; a PDB cannot prevent those.

**Graceful shutdown / SIGTERM / SIGKILL** — *Signals* are small messages the operating system sends to a program. **SIGTERM** ("please terminate") asks it to finish up and exit; a well-written program can catch it and clean up. **SIGKILL** cannot be caught: the program is destroyed instantly. Kubernetes sends SIGTERM, waits, then SIGKILL.

**`terminationGracePeriodSeconds: 30`** — The waiting time between SIGTERM and SIGKILL. Default 30 seconds.

**In-flight request / drain / connection** — A request being processed right now. *Draining* means finishing existing work while refusing new work. A *connection* is an open communication channel between two programs; *502* is a web error code meaning "bad gateway", seen by clients when the server drops mid-request.

**Signal handler / `isShuttingDown = true`** — A function the program registers to run when a signal arrives. `isShuttingDown = true` sets a flag variable so the program knows to stop accepting new work (`=` assigns a value).

**Flush caches / background workers** — Writing pending data to permanent storage and stopping side tasks before exit.

**Spring Boot settings** — `server.shutdown=graceful` enables draining; `spring.lifecycle.timeout-per-shutdown-phase=20s` limits it to 20 seconds.

**Node.js code (`process.on('SIGTERM', () => { server.close(() => { process.exit(0); }); });`)** — Node.js is a way to run JavaScript on servers. The outer part: when the process receives SIGTERM, run the function after `=>` (an *arrow function*, a short unnamed function). The inner part: `server.close` stops accepting new connections and calls the inner function when old ones finish; `process.exit(0)` ends the program with code `0`, meaning "success".

**Endpoint-removal propagation delay (100-500ms)** — Removing a pod from a Service takes a moment to reach every node's rules, so for a fraction of a second requests may still arrive after shutdown starts. *(ms explained in "1. etcd — The Foundation" above)*

**`preStop` hook / `lifecycle` / `exec` / `command`** — A *hook* is code run at a particular moment. `preStop` runs *before* SIGTERM. `exec` runs a command inside the container: `["/bin/sh", "-c", "sleep 5"]` starts the shell (`/bin/sh`), `-c` tells it to run the following text, and `sleep 5` just waits 5 seconds. That pause gives the network time to stop sending requests.
- *Timing:* 5 s preStop + up to 25 s drain = 30 s grace period.

</details>

**Deployment rolling update:**
```yaml
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1    # At most 1 pod can be unavailable during update
      maxSurge: 1          # At most 1 extra pod above desired count
  # Update sequence with 5 replicas:
  # Start: 5 v1 pods
  # Step 1: Create 1 v2 pod (now 5v1 + 1v2 = 6 total, surge=1)
  #         Wait for v2 pod to be Ready
  # Step 2: Terminate 1 v1 pod (now 4v1 + 1v2 = 5 total)
  # Step 3: Create 1 v2 pod (now 4v1 + 2v2 = 6, then 3v1 + 2v2 = 5)
  # ... repeat until 0v1 + 5v2
```

**minReadySeconds — the critical missing piece:**
```yaml
spec:
  minReadySeconds: 30
  # Pod must be Ready for 30 consecutive seconds before it's considered "available"
  # Without this: pod passes readiness probe once → marked Available → old pod terminated
  #               But: pod might fail again after 1 second (transient startup success)
  # With minReadySeconds: pod must sustain readiness for 30s before old pod is removed
  # → catches pods that are intermittently ready during startup
```

**Readiness probe design:**
```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness  # Spring Boot readiness endpoint
    port: 8080
  initialDelaySeconds: 20   # wait 20s before first probe (JVM startup)
  periodSeconds: 5           # probe every 5 seconds
  failureThreshold: 3        # 3 consecutive failures = not ready (15 seconds)
  successThreshold: 1        # 1 success = ready
  timeoutSeconds: 3          # probe times out after 3s
  
# What the readiness probe should check:
#   ✅ Can this pod serve traffic? (DB connection, dependencies up, cache warm)
#   ❌ Is the pod alive? (that's livenessProbe's job)
#   ❌ Are all external dependencies healthy? (if payment depends on Stripe,
#       Stripe outage shouldn't make payment pod not-ready — it should still
#       serve requests and return errors gracefully)

livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 5    # 5 failures = restart the pod
  # livenessProbe only restarts deadlocked pods — don't make it too sensitive
  # A pod that fails liveness is RESTARTED (not just removed from LB)
  # Overly sensitive liveness = pods restarting under temporary load
```

**Pod Disruption Budget (PDB) — protecting against simultaneous evictions:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-service-pdb
spec:
  minAvailable: 2        # always keep at least 2 pods available
  # OR: maxUnavailable: 1  (allow at most 1 pod unavailable at a time)
  selector:
    matchLabels:
      app: payment-service

# PDB enforces: during voluntary disruptions (node drains, cluster upgrades),
# Kubernetes will not evict a pod if it would violate the PDB.

# Voluntary disruptions:
#   - kubectl drain node (for maintenance)
#   - Cluster autoscaler scale-down
#   - Rolling update (but rollout respects maxUnavailable separately)
#   - Node upgrade

# What PDB does NOT protect against:
#   - Hardware failure (involuntary disruption — pod dies regardless)
#   - Pod crashes (OOM, liveness failure)

# Warning: PDB with minAvailable = replicas will block all node drains!
#           Always minAvailable < replicas (leave room for 1 disruption)
```

**Graceful shutdown — the SIGTERM lifecycle:**
```
When Kubernetes terminates a pod:
  1. Pod removed from Service Endpoints (stops receiving new requests)
  2. SIGTERM sent to container (application must handle this signal)
  3. terminationGracePeriodSeconds: 30 (default — time given to graceful shutdown)
  4. SIGKILL sent after grace period (force kill)

Application behavior on SIGTERM:
  1. Stop accepting new connections (signal handler: set isShuttingDown = true)
  2. Wait for in-flight requests to complete (drain active requests)
  3. Close DB connections, flush caches, stop background workers
  4. Exit cleanly

Common mistake: application ignores SIGTERM → Kubernetes waits 30s → SIGKILL
  → In-flight requests are abruptly cut off → 502 errors for clients
  → Connections reset, transactions potentially incomplete

Spring Boot:
  server.shutdown=graceful        # enables graceful shutdown
  spring.lifecycle.timeout-per-shutdown-phase=20s  # 20s to drain

Node.js:
  process.on('SIGTERM', () => {
    server.close(() => { process.exit(0); }); // close server, allow drain
  });

Kubernetes delay for endpoint removal propagation:
  Step 1 (endpoint removal) → Step 2 (SIGTERM) happen simultaneously.
  But: Service endpoint removal propagates through kube-proxy iptables with a delay.
  During this propagation delay (100-500ms): new requests still arrive at the pod.
  Fix: preStop lifecycle hook with a sleep:
  
  lifecycle:
    preStop:
      exec:
        command: ["/bin/sh", "-c", "sleep 5"]  # wait 5s for endpoint removal to propagate
  # Then SIGTERM fires → graceful drain
  # Total: 5s (preStop) + up to 25s (drain) = 30s grace period
```

### 6. Horizontal Pod Autoscaling (HPA)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Autoscaling / horizontal scaling** — Changing capacity automatically. *Horizontal* means adding or removing copies. The HPA does this for pods *(explained fully in "Learning Objectives" above)*.

**Observed metrics** — Measurements read from running pods *(metrics explained fully in "Prerequisites" above)*, such as CPU use.

**YAML fields**
- `scaleTargetRef` — which object to scale (the Deployment `payment-service`).
- `minReplicas: 3` / `maxReplicas: 50` — floor and ceiling for the number of copies.
- `metrics` — the list of measurements that drive scaling.

**Metric types** — `Resource` (CPU or memory as reported by Kubernetes), `Pods` (a custom number reported per pod).
- **`averageUtilization: 60`** — *Utilization* is usage as a percentage of the *request*. Scale up when average CPU use is above 60 percent of requested CPU.
- **`averageValue: 512Mi`** — an absolute average memory figure (`Mi` explained in "3. Resource Requests and Limits" above).
- **Custom metric (`http_requests_per_second`)** — A number your own application exposes, delivered to the HPA through **Prometheus Adapter**, a bridge between Prometheus and Kubernetes. **RPS (requests per second)** is how many requests arrive each second. `1000m` here uses the milli unit: 1000m = 1, so "target 1 request/second per pod".

**`behavior` / `scaleDown` / `scaleUp`** — Rules controlling *how fast* to scale.
- **Stabilization window** — A waiting period during which the HPA uses the highest (for scale-down) recent recommendation to avoid flapping. `300` seconds = 5 minutes for scale-down; `30` s for scale-up.
- **Flapping** — Rapidly scaling up and down, wasting effort.
- **`policies`** — Limits on speed: `type: Percent, value: 20, periodSeconds: 60` = remove at most 20 percent of pods per minute; `type: Percent, value: 100, periodSeconds: 15` = at most double every 15 s; `type: Pods, value: 4` = or add at most 4 pods.
- **`selectPolicy: Max`** — when several policies apply, choose the one permitting the biggest change (fastest scale-up).

**Scaling formula** — `desiredReplicas = ceil(currentReplicas × (currentMetric / desiredMetric))`. *`ceil`* ("ceiling") rounds *up* to the next whole number, because you cannot run 6.67 pods. `×` is multiply; `/` is divide.
- *Example:* 5 pods at 80 percent CPU, target 60: 5 × (80 / 60) = 5 × 1.333 = 6.67, rounded up = **7**. 5 pods at 30 percent: 5 × 0.5 = 2.5, rounded up = **3**, but the scale-down window delays acting.

**`--horizontal-pod-autoscaler-sync-period`** — A flag setting how often the HPA re-evaluates; the default is every 15 seconds.

**KEDA (Kubernetes Event-Driven Autoscaling)** — An add-on that scales on external signals the HPA cannot read by itself, even scaling to zero when idle.
- **ScaledObject** — The KEDA object describing the scaling rule; `minReplicaCount`/`maxReplicaCount` are floor and ceiling.
- **Triggers** — The signals: `kafka` and `prometheus` here.
- **Kafka** — A widely used system for passing streams of messages between programs. A **topic** is a named stream (`orders.created`); a **consumer group** is a team of programs sharing the work of reading it; **bootstrap servers** is the address used to first connect; **consumer lag** is how many messages are waiting unread — a good measure of "behind on work". `lagThreshold: "100"` adds a pod per 100 waiting messages. `offsetResetPolicy: latest` says where to start reading if there is no saved position (offset): the newest message.
- **Prometheus trigger / `query`** — `sum(rate(http_requests_total{service="payment"}[1m]))` is a Prometheus query: `rate(...[1m])` = per-second increase averaged over the last minute; `sum` adds them across all pods; `{service="payment"}` filters by label.

</details>

HPA scales deployment replicas based on observed metrics:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payment-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-service
  minReplicas: 3
  maxReplicas: 50
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60  # scale when average CPU > 60% of requests
    - type: Resource
      resource:
        name: memory
        target:
          type: AverageValue
          averageValue: 512Mi    # scale when average memory > 512Mi
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second  # custom metric (from Prometheus Adapter)
        target:
          type: AverageValue
          averageValue: 1000m   # target 1 RPS per pod (1000m = 1)
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # wait 5 minutes before scaling down
      policies:
        - type: Percent
          value: 20             # scale down at most 20% of pods per minute
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 30   # scale up quickly (30s)
      policies:
        - type: Percent
          value: 100            # can double pod count per 15 seconds
          periodSeconds: 15
        - type: Pods
          value: 4              # or add at most 4 pods per 15 seconds
          periodSeconds: 15
      selectPolicy: Max         # use whichever policy allows more pods (faster scale-up)
```

**HPA scaling algorithm:**
```
desiredReplicas = ceil(currentReplicas × (currentMetric / desiredMetric))

Example: 5 pods, CPU utilization = 80%, target = 60%
  desiredReplicas = ceil(5 × (80 / 60)) = ceil(6.67) = 7

Example: 5 pods, CPU = 30%, target = 60%
  desiredReplicas = ceil(5 × (30 / 60)) = ceil(2.5) = 3
  (But scale-down stabilization window = 300s → scale-down delayed)

HPA does NOT scale below minReplicas or above maxReplicas.
HPA evaluates every 15 seconds (default: --horizontal-pod-autoscaler-sync-period).
```

**KEDA (Kubernetes Event-Driven Autoscaling):**
For scaling based on external signals that HPA can't handle natively:
```yaml
# Scale payment-service based on Kafka consumer lag:
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: payment-kafka-scaler
spec:
  scaleTargetRef:
    name: payment-service
  minReplicaCount: 2
  maxReplicaCount: 100
  triggers:
    - type: kafka
      metadata:
        bootstrapServers: kafka.production:9092
        consumerGroup: payment-service
        topic: orders.created
        lagThreshold: "100"   # add 1 pod per 100 messages of lag
        offsetResetPolicy: latest
    - type: prometheus
      metadata:
        serverAddress: http://prometheus:9090
        metricName: http_requests_per_second
        threshold: "1000"
        query: sum(rate(http_requests_total{service="payment"}[1m]))
```

### 7. Cluster Autoscaling

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Cluster Autoscaler (CA)** — The component that adds or removes *nodes* (whole computers) based on whether pods fit *(explained fully in "Learning Objectives" above)*.

**Scheduling pressure / Pending pod** — Pods waiting because no node has room *(Pending explained fully in "Learning Objectives" above)*. That is the signal to add a node.

**Cloud provider / AWS ASG / GKE MIG / Azure VMSS** — A *cloud provider* rents computers by the hour (AWS = Amazon Web Services, GCP = Google Cloud, Azure = Microsoft). Each has a "group of identical rentable machines that can grow and shrink": **ASG** (Auto Scaling Group) on AWS, **MIG** (Managed Instance Group) on Google's GKE (Google Kubernetes Engine, its managed Kubernetes), **VMSS** (Virtual Machine Scale Set) on Azure. CA asks these groups for more machines.

**Scale-up / scale-down** — Growing and shrinking capacity. A new node takes 2-5 minutes to join, which is slow compared with starting a pod.

**Underutilized / `<50% requested`** — A node whose reserved (not actual) resources are under half its capacity. If unneeded for 10+ minutes and its pods fit elsewhere, CA drains and removes it.

**Drain / evict / respecting PDBs** — Politely moving pods off a node. Pod Disruption Budgets *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)* can block this, leaving the node in place — and costing money.

**Helm values** — *Helm* is the "package manager" for Kubernetes: it installs applications from templated bundles, and a *values* file customises them. The listed settings:
- `balance-similar-node-groups` — spread new nodes evenly across similar groups.
- `scale-down-utilization-threshold: 0.5` — consider nodes below 50 percent used.
- `scale-down-delay-after-add: 10m` — wait ten minutes after a scale-up before shrinking (`m` = minutes).
- `scale-down-unneeded-time: 10m` — a node must be idle that long.
- `max-node-provision-time: 15m` — give up if a node has not joined by then.

**Node groups / instance type** — Sets of identical nodes. An *instance type* is the size/model of rented computer.

**On-demand vs spot** — *On-demand* nodes are reliable and pay-as-you-go. *Spot* nodes are cheaper but the cloud may reclaim them with about two minutes' warning *(explained fully in "2. The Scheduler — Pod Placement" above)*.

**Baseline** — The minimum, always-present capacity.

**Critical APIs / stateful services** — *Stateful* services (like databases) keep data on disk and must not vanish unexpectedly, so they go on on-demand nodes; batch jobs that can restart are fine on spot.

**`preStop` handlers** — Cleanup code before shutdown *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*, important when spot nodes disappear.

</details>

The Cluster Autoscaler (CA) adds and removes nodes based on pod scheduling pressure:

```
Scale-up trigger:
  A pod is Pending (cannot be scheduled) because no node has enough resources.
  CA: evaluates if adding a node would allow the pod to be scheduled.
  CA: requests new node from cloud provider (AWS ASG, GKE MIG, Azure VMSS).
  New node: joins cluster within 2-5 minutes.
  Pod: scheduled on new node.

Scale-down trigger:
  A node is underutilized (<50% requested) for 10+ minutes.
  CA: can all pods on this node fit on other nodes?
  Yes: evict pods (respecting PDBs!) → cloud provider terminates node.
  
PDB interaction with CA scale-down:
  CA respects PDB: if evicting pods would violate PDB → node NOT drained.
  Common pattern: PDB too restrictive → CA cannot scale down any nodes.
  
Cluster Autoscaler configuration (helm values):
  balance-similar-node-groups: true     # balance pods across node groups
  scale-down-utilization-threshold: 0.5 # drain nodes below 50% utilization
  scale-down-delay-after-add: 10m       # don't scale down too quickly after scale-up
  scale-down-unneeded-time: 10m         # node must be unneeded for 10m before drain
  max-node-provision-time: 15m          # fail if node doesn't join within 15 minutes

Node groups by instance type (spot vs on-demand):
  On-demand group: 3-10 nodes (baseline, always available)
  Spot group: 0-50 nodes (cheap, can be reclaimed by cloud provider 2-min notice)
  
  Workloads on spot: batch jobs, non-critical services with preStop handlers
  Workloads on on-demand: databases, stateful services, critical APIs
```

### 8. RBAC and Security

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**RBAC (Role-Based Access Control)** — Permissions given through roles *(explained fully in "Learning Objectives" above)*.

**Authentication vs authorization** — *Authentication* proves who you are; *authorization* decides what you may do. RBAC handles the second.

**Identity / ServiceAccount** — A *ServiceAccount* is the identity a pod uses when it talks to the Kubernetes API, like a user account for programs.

**Role / ClusterRole** — A *Role* lists permissions inside one namespace; a *ClusterRole* lists permissions across the whole cluster.

**RoleBinding / ClusterRoleBinding** — The link granting a role to a ServiceAccount, user, or group — in one namespace or cluster-wide. Roles do nothing until bound.

**Principle of least privilege** — Give every person or program only the access it needs, nothing more, so that damage from mistakes or break-ins is small.
- *Analogy:* the hotel cleaner's key opens the rooms, not the safe.

**`cluster-admin`** — The all-powerful ClusterRole. A pod holding it can do anything, so a break-in to that pod is a break-in to the cluster.

**Verbs and resources** — A rule says which actions on which kinds of things: *verbs* (`get`, `list`, `watch`) and *resources* (`secrets`, `configmaps`). `resourceNames` narrows it to named objects. `apiGroups: [""]` is the "core" group, where the basic objects live. *(Secrets and ConfigMaps explained fully in "1. etcd — The Foundation" above.)*

**Multi-document YAML (`---`)** — Three dashes separate several objects in one file.

**YAML fields** — `subjects` (who gets the permission), `roleRef` (which role), `namespace`, `metadata.name`.

**Pod Security Standards (PSS) / PodSecurityPolicy** — Built-in rules classifying how risky a pod's settings are: *privileged*, *baseline*, and *restricted* (strictest). PodSecurityPolicy was the older, removed mechanism PSS replaced. Enforced by labels on the namespace: `enforce` (reject), `audit` (record), `warn` (show a warning).

**What "restricted" requires**
- **Privileged container** — one with nearly full power over the host machine. Forbidden.
- **Host network / PID / IPC sharing** — letting a container see the node's network, processes, or inter-process communication. Forbidden.
- **`runAsNonRoot: true` / `runAsUser: 10001`** — *root* is the all-powerful administrator account on Linux. Running as an ordinary numbered user limits the damage of a break-in.
- **`readOnlyRootFilesystem: true`** — the container cannot modify its own files, so attackers cannot plant programs.
- **`allowPrivilegeEscalation: false`** — prevents a program from gaining more rights than it started with.
- **Capabilities / `drop: ["ALL"]`** — Linux splits root's power into small "capabilities"; dropping all of them and adding back only needed ones minimises risk.
- **seccomp (`RuntimeDefault`, `Localhost`)** — a filter that blocks dangerous requests a program can make to the kernel; `RuntimeDefault` uses the runtime's standard filter.

**`securityContext`** — The YAML section where a pod or container's security settings live.

</details>

**RBAC model:**
```
RBAC building blocks:
  ServiceAccount: identity for a pod (like a user account for services)
  Role: set of permissions (in a namespace)
  ClusterRole: set of permissions (cluster-wide)
  RoleBinding: bind Role to ServiceAccount/User/Group in a namespace
  ClusterRoleBinding: bind ClusterRole cluster-wide

Principle of least privilege:
  Each pod's ServiceAccount: only the permissions it needs, nothing more.
  
Example: payment-service needs to read Secrets in its namespace only:
  ServiceAccount: payment-service
  Role: read-secrets (verbs: get, list, watch; resources: secrets; namespace: production)
  RoleBinding: payment-service → read-secrets
  
  NOT: binding ClusterRole cluster-admin to a pod ServiceAccount
       (common mistake in tutorials → pods have full cluster control)
```

```yaml
# Minimal RBAC for a typical service:
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payment-service
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: payment-service-role
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["payment-db-credentials", "stripe-api-key"]  # specific secrets only
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: payment-service-binding
  namespace: production
subjects:
  - kind: ServiceAccount
    name: payment-service
    namespace: production
roleRef:
  kind: Role
  name: payment-service-role
  apiGroup: rbac.authorization.k8s.io
```

**Pod Security Standards (replacing PodSecurityPolicy):**
```yaml
# Enforce restricted security for namespace:
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted

# "restricted" level requires:
#   - No privileged containers
#   - No host network/PID/IPC sharing
#   - Non-root user (runAsNonRoot: true)
#   - Read-only root filesystem (readOnlyRootFilesystem: true)
#   - Drop all capabilities, add only needed ones
#   - seccomp profile set (RuntimeDefault or Localhost)
```

```yaml
# Secure pod spec (restricted compliant):
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

---

## Step-by-Step Execution

### Diagnosing a CrashLoopBackOff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Diagnosing** — Systematically finding the cause of a problem, like a doctor working from symptoms to a cause. The section is a checklist for doing that on a broken pod.

**CrashLoopBackOff** — A pod status meaning the program keeps starting, crashing, and being restarted, with growing waits between attempts *(explained fully in "Learning Objectives" above)*.

**Command-line / shell / terminal** — A *terminal* is a window where you type text commands; the *shell* is the program that reads them. Lines starting with `#` in the snippet are comments (notes for people, ignored by the computer). *(`#` explained fully in "1. etcd — The Foundation" above)*

**`kubectl get pods -n production`** — `get` lists objects; `pods` is the kind to list; `-n production` (short for `--namespace`) restricts it to the `production` namespace *(namespace explained fully in "4. Kubernetes Networking" above)*. A *flag* such as `-n` is an option that changes how a command behaves.

**Output columns** — `NAME` (the pod's name), `READY` (`0/1` = zero of one container ready), `STATUS` (its state), `RESTARTS` (how many times it has been restarted — here 7), `AGE` (time since it was created — here 12 minutes).

**Pod name `payment-service-abc-xyz`** — Kubernetes adds random suffixes to the Deployment's name so each pod name is unique.

**`kubectl describe pod ... -n production`** — Prints the pod's full details and its *events*: a short log of what Kubernetes did and what went wrong (for example "Liveness probe failed" or "OOMKilled"). Start here.

**Liveness probe / OOMKilled / exit code** — The restart-if-stuck check and the memory-limit kill *(both explained fully in "Learning Objectives" and "5. Rolling Deployments and Zero-Downtime Strategies" above)*. An *exit code* is a number a program reports when it ends: `0` means success, anything else means some kind of failure.

**`kubectl logs <pod>`** — Shows the text the program printed. A *log* is a running diary a program writes about what it is doing, including errors.
- **`--previous`** — Shows the log of the *previous* (crashed) container instead of the new one that has barely started. Usually the only place the real error message is.

**Stack trace** — The list of function calls active at the moment a program crashed, printed with the error. It points to the line of code at fault.

**`kubectl exec -it <pod> -n production -- /bin/sh`** — Opens a command prompt *inside* a running container. `exec` runs a command in the container; `-i` keeps your keyboard connected (interactive) and `-t` gives a proper terminal; `--` marks the end of kubectl's own flags; `/bin/sh` is the shell to start. It works only while the container is alive, hence "if there's a brief window".

**`kubectl get events -n production --sort-by='.lastTimestamp' | tail -20`** — Lists recent cluster events for the namespace, sorted by the time they last happened. The `|` ("pipe") hands the output of the left command to the right command. `tail -20` shows only the last 20 lines (the newest). `.lastTimestamp` is a dotted path to the field to sort by.

**Exit code 1** — A generic "the application hit an error" — read the logs.

**Exit code 137 (SIGKILL)** — Programs killed by a signal exit with 128 plus the signal number; SIGKILL is signal 9, so 128 + 9 = 137. Almost always the kernel's out-of-memory kill. Fix: raise the memory limit (or find the leak). *(SIGKILL explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*

**Exit code 143 (SIGTERM)** — 128 + 15 (SIGTERM) = 143. The program was asked to stop and exited, typically because Kubernetes was shutting it down; if it keeps happening, check how shutdown is handled.

**Liveness probe failing / deadlock / `initialDelaySeconds` / `failureThreshold`** — If a slow-starting app is checked too soon or too strictly, it is restarted before it finishes starting. The fix is to wait longer before the first check (`initialDelaySeconds`) or tolerate more failures (`failureThreshold`), or fix the bug if the program is truly stuck.

</details>

```bash
# Pod in CrashLoopBackOff:
kubectl get pods -n production
# NAME                        READY   STATUS             RESTARTS   AGE
# payment-service-abc-xyz     0/1     CrashLoopBackOff   7          12m

# Step 1: Get events:
kubectl describe pod payment-service-abc-xyz -n production
# Look for: "Liveness probe failed", "OOMKilled", "Error", reason, exit codes

# Step 2: Get current logs:
kubectl logs payment-service-abc-xyz -n production

# Step 3: Get previous container logs (from before the last crash):
kubectl logs payment-service-abc-xyz -n production --previous
# This is the log from the crashed instance → shows the actual error

# Step 4: Exec into a running pod (if there's a brief window):
kubectl exec -it payment-service-abc-xyz -n production -- /bin/sh

# Step 5: Check events across namespace:
kubectl get events -n production --sort-by='.lastTimestamp' | tail -20

# Common CrashLoopBackOff causes and diagnosis:
# Exit code 1:  Application error. Check --previous logs for stack trace.
# Exit code 137 (SIGKILL): OOMKilled. Check describe pod → "OOMKilled".
#              Fix: increase memory limits
# Exit code 143 (SIGTERM): Not handling SIGTERM gracefully.
# Liveness probe failing: App deadlocked or slow to start.
#              Fix: increase initialDelaySeconds, failureThreshold, or fix the bug.
```

### Diagnosing Pending Pods

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Pending pod** — A pod accepted by the cluster but not yet placed on a node *(explained fully in "Learning Objectives" above)*. If it stays Pending, something prevents scheduling.

**`kubectl get pods` / `kubectl describe pod`** — List pods, and print one pod's details and events *(explained fully in "Diagnosing a CrashLoopBackOff" above)*. The `STATUS` here is `Pending` and `AGE` is 30m (30 minutes — far too long).

**ml-job** — A pod running a *machine-learning* job: a program that trains a model that learns patterns from data. Such jobs often ask for large amounts of memory or graphics chips.

**Events section / "0/8 nodes are available"** — The scheduler's report: of 8 nodes, 0 are suitable, followed by the reason for each.

**Insufficient memory** — No node has enough unreserved memory for the pod's *request*. Fix: add nodes (scale up) or ask for less.

**Taint / toleration** — `node(s) had taint {dedicated: ml-nodes}` means every node is reserved for something else and the pod does not carry the matching toleration. *(explained fully in "2. The Scheduler — Pod Placement" above)*

**Unbound immediate PersistentVolumeClaim** — The pod needs durable storage (a PVC *(explained fully in "2. The Scheduler — Pod Placement" above)*), but that storage request has not been matched to an actual disk yet. Causes: a missing or wrong *storage class* (the "type of disk" setting such as fast-ssd) or the disk being in a different zone than any free node.

**Pod affinity rules not matched** — The placement rules are impossible to satisfy; typically required anti-affinity that is too strict. Relax it to *preferred*. *(explained fully in "2. The Scheduler — Pod Placement" above)*

**`kubectl describe nodes | grep -A 5 "Allocated resources"`** — `describe nodes` prints details for all nodes, the pipe `|` passes that text to `grep`, a text-search tool, which prints lines matching the phrase plus `-A 5` (five lines *after* each match). The result is the "Allocated resources" table: totals of CPU and memory requests and limits per node.

**~95% requests** — If nodes are ~95 percent reserved the cluster is *full on paper* even if actual usage is low. Add nodes or shrink over-large requests.

</details>

```bash
kubectl get pods -n production
# NAME                        READY   STATUS    RESTARTS   AGE
# ml-job-abc                  0/1     Pending   0          30m

kubectl describe pod ml-job-abc -n production
# Events section shows WHY:
# "0/8 nodes are available: 8 Insufficient memory."
#   → No node has enough memory → scale up or reduce memory requests
# "0/8 nodes are available: 8 node(s) had taint {dedicated: ml-nodes}"
#   → Pod needs toleration for the taint
# "0/8 nodes are available: 8 pod has unbound immediate PersistentVolumeClaims"
#   → PVC not bound (storage class issue, zone mismatch)
# "Unschedulable: 0/8 nodes are available: 8 node(s) didn't match pod affinity rules"
#   → PodAntiAffinity too strict → relax to Preferred

# Check node resources:
kubectl describe nodes | grep -A 5 "Allocated resources"
# Shows: CPU requests/limits and memory requests/limits per node
# If all nodes at ~95% memory requests: need more nodes or smaller requests
```

---

## Deep Dive

### How kubectl apply Works — Server-Side Apply

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**`kubectl apply -f deployment.yaml`** — Sends the object described in the file `deployment.yaml` to the cluster. `-f` means "from this file". *(kubectl apply explained fully in "Intuition" above)* A file describing an object is called a *manifest*.

**Client-side vs server-side** — *Client* is the program making a request (your `kubectl`); *server* is the program answering (the API server). *Client-side apply* does the merging work on your machine; *server-side apply* does it in the API server.

**Merge / three-way merge** — Combining changes. A *three-way merge* compares three versions — what is live now, what you applied last time, and your new file — so it can tell "I deleted this setting" apart from "someone else added it".

**PUT / PATCH** — Two HTTP request types *(HTTP explained fully in "1. etcd — The Foundation" above)*. `PUT` replaces a whole object; `PATCH` changes only parts of it.

**Multiple actors / last writer wins** — Several tools (kubectl, Helm, ArgoCD) may edit the same object. In "last writer wins" whoever writes last silently overwrites earlier changes — like two people editing the same document copy and saving over each other.
- **Helm** — The Kubernetes package manager *(explained fully in "7. Cluster Autoscaling" above)*.
- **ArgoCD** — A tool that keeps the cluster matched to a Git repository ("GitOps", explained in "Common Senior Engineer Mistakes" below).
- **Kyverno** — A tool that enforces policies on objects (for example "all pods must have limits").

**Field manager / ownership** — Server-side apply records *which tool owns each field*. If two tools try to own the same field, the second gets a **conflict error** instead of silently winning. That makes shared management safe.

**`--server-side`** — The flag that turns it on. It became the default recommendation in Kubernetes 1.22 (versions are numbered; "k8s 1.22" means Kubernetes version 1.22).

**`spec.template`, `spec.replicas`** — Dotted paths *(explained in "Kubernetes Control Plane Architecture" above)*: `spec.template` is the pod description inside a Deployment; `spec.replicas` is the copy count. The text shows ArgoCD owning the template while the HPA owns the replica count, so `kubectl apply` cannot undo the autoscaler's decision.

</details>

```
Traditional (client-side apply):
  kubectl apply -f deployment.yaml
  
  1. kubectl reads the current resource from API server
  2. kubectl merges changes (3-way merge: current, previous applied, new)
  3. kubectl sends PUT/PATCH to API server
  
  Problem: multiple actors (kubectl, Helm, ArgoCD) may conflict → last writer wins
           → fields from other managers get overwritten silently

Server-side apply (default since k8s 1.22):
  kubectl apply --server-side -f deployment.yaml
  
  1. kubectl sends the full manifest to API server
  2. API server does the merge (server-side), tracking field managers
  3. Each field has an owner: "kubectl", "helm", "kyverno", etc.
  4. If two managers try to own the same field → conflict error (not silent overwrite)
  
  This is why ArgoCD and Helm can coexist safely:
  ArgoCD manages: spec.template, spec.replicas
  HPA manages: spec.replicas (HPA is a field manager)
  kubectl apply: cannot accidentally overwrite HPA's replica count
```

### StatefulSets — For Stateful Workloads

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Stateful vs stateless** — A *stateless* program keeps nothing important between requests, so any copy is as good as any other and a copy can be thrown away freely. A *stateful* program remembers things (like a database holding your orders), so each copy has its own identity and data that must survive restarts.

**StatefulSet** — The Kubernetes object for stateful programs *(introduced in "Kubernetes Control Plane Architecture" above)*. It gives every pod a fixed name and its own storage, and starts and stops pods in order.

**PostgreSQL (`postgres`)** — A popular free database. The example runs three copies: one *primary* that accepts writes and others that copy it.

**YAML keys**
- `apiVersion: apps/v1`, `kind: StatefulSet`, `metadata.name` — identify the object type and name.
- `serviceName: postgres` — the *headless Service* *(explained fully in "4. Kubernetes Networking" above)* that provides each pod's stable DNS name; it must match.
- `replicas: 3` — three pods.
- `selector.matchLabels` — which pods belong to this set *(selectors explained in "The Reconciliation Loop" above)*.
- `template` — the pod blueprint used to create each pod.
- `containers` — the list of containers in the pod; `name`, `image: postgres:15` (which packaged program and version to run; `:15` is the version tag).
- `volumeMounts` / `mountPath: /var/lib/postgresql/data` — attach a storage volume to the container at that folder path, where Postgres keeps its data files.
- `volumeClaimTemplates` — a recipe that makes a *separate* storage claim for every pod (a *PVC*, explained fully in "2. The Scheduler — Pod Placement" above).
- `accessModes: ["ReadWriteOnce"]` — the disk can be attached for reading and writing by a single node at a time.
- `storageClassName: fast-ssd` — which kind of disk to use (fast SSD *(explained fully in "1. etcd — The Foundation" above)*).
- `resources.requests.storage: 100Gi` — a 100-gibibyte disk *(`Gi` explained fully in "3. Resource Requests and Limits" above)*.

**Stable names / DNS / storage** — Pods are named `postgres-0`, `postgres-1`, `postgres-2` (not random suffixes). `postgres-0` always gets its own disk `data-postgres-0` and DNS name `postgres-0.postgres.production.svc.cluster.local`, even after a restart.

**Ordered startup / shutdown** — `postgres-0` must be Ready before `postgres-1` starts; shutdown runs in reverse order. This is essential for databases that must start the primary first.

**Leader election / primary** — *Leader election* is how a group chooses one member to be in charge. A fixed identity (`postgres-0`) gives an easy rule: "zero is the leader candidate". *(leader explained in "Prerequisites" above, under Raft)*

</details>

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres  # must match headless service name
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    spec:
      containers:
        - name: postgres
          image: postgres:15
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:          # unique PVC per pod
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 100Gi

# StatefulSet guarantees:
#   Stable pod names: postgres-0, postgres-1, postgres-2 (not random hashes)
#   Stable DNS: postgres-0.postgres.production.svc.cluster.local
#   Stable storage: postgres-0 always gets the same PVC (data-postgres-0)
#   Ordered startup: postgres-0 starts and is Ready before postgres-1 starts
#   Ordered shutdown: postgres-2 terminates before postgres-1 (reverse order)
#
# These properties enable leader election:
#   postgres-0 is always the primary candidate (known identity)
```

---

## Real-World Example

### Kubernetes at Google — Borg's Legacy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Legacy** — What is passed down from an earlier version. Borg's ideas live on in Kubernetes.

**Google / Borg** — *Google* is the company that created Kubernetes. *Borg* is Google's private internal system, used since 2003, that decides which of its programs run on which of its machines. Kubernetes is its open-source descendant. (The name comes from the *Star Trek* collective.)

**Declarative vs imperative** — *Imperative* = give orders step by step ("start X on server Y"). *Declarative* = state the goal ("10 copies of this service") and let the system work out the steps. Declarative systems can fix themselves. *(explained fully in "Intuition" above)*

**Replicas** — Identical copies of a program *(explained fully in "The Reconciliation Loop" above)*.

**Resource quota / resource isolation** — A *quota* caps what a team or job may use. *Isolation* means one program's greed cannot hurt its neighbours. "Runaway job" = a program consuming far more than expected.
- *Why it matters:* without it, one buggy job can slow the whole fleet.

**Heterogeneous workloads** — Programs of different types sharing the same machines. *Long-running services* run forever and use steady, modest CPU. *Batch jobs* run to completion in bursts *(explained fully in "Why This Matters" above)*. Mixing them keeps machines busy.

**Constraint satisfaction problem** — A puzzle of finding a solution that meets many rules at once (like making a timetable). Scheduling is exactly that.

**Omega-style simulation / feasibility checks** — *Omega* was a later Google scheduler design. A *feasibility check* asks "could this pod legally run on this node?". Doing thousands per second is what the scheduler's filter step does.

**Machine, cluster, 10,000+** — A Borg cluster has more than ten thousand machines; "millions of jobs per day" gives a sense of the scale.

**Utilization / bare metal** — *Utilization* is the percentage of capacity actually in use. *Bare metal* means running directly on physical servers without an orchestrator. The text claims Borg reaches 80+ percent versus 10-30 percent for unmanaged servers — meaning far less wasted hardware.

</details>

Kubernetes was inspired by Google's internal cluster management system, Borg, which has managed Google's production workloads since 2003.

**Key lessons from Borg that shaped Kubernetes:**

1. **Declarative, not imperative:** "I want 10 replicas of this service" rather than "start pod X on server Y." This enables self-healing — Kubernetes figures out how to achieve the goal.

2. **Resource quotas from day one:** Borg enforced CPU/memory requests and limits from the start. Google learned that without resource isolation, one runaway job affects the entire fleet.

3. **Heterogeneous workloads on shared infrastructure:** Long-running services (low CPU, consistent) and batch jobs (bursty CPU) share the same machines. Scheduling intelligence ensures they don't fight for resources.

4. **The scheduler is a constraint satisfaction problem:** Borg's scheduler runs Omega-style simulation — thousands of feasibility checks per second. Kubernetes's scheduler is a simplified version of the same model.

**Borg statistic:** At Google's scale, 10,000+ machines per cluster, millions of jobs per day. Borg achieves 80%+ cluster utilization (industry average: 10-30% on bare metal without orchestration).

---

## Failure Scenarios

### Scenario 1: Rolling Update Outage from Missing PDB

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Failure scenario** — A story of how a system breaks, used to learn from it.

**Deployment / replicas / PodDisruptionBudget** — The copy-count object and the "never below N" rule *(explained fully in "Mental Model", "The Reconciliation Loop" and "Learning Objectives" above)*. "No PDB configured" is the cause of the story.

**Cluster upgrade / node drain** — Upgrading Kubernetes means upgrading each node, one at a time. Before upgrading a node, the operator *drains* it: marks it unschedulable and evicts its pods so they move elsewhere.
- **`kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data`** — `drain` is the action; `node-1` the node. **DaemonSet** pods are "one per node" system helpers (logging, networking) that cannot be moved, so `--ignore-daemonsets` skips them. **emptyDir** is temporary scratch storage that dies with the pod, so `--delete-emptydir-data` acknowledges that its contents will be lost.

**Evicted simultaneously / capacity** — All three pods on the node are removed at once. *Capacity* is how much work the service can handle. 5 replicas minus 3 evicted = 2 left = 40 percent capacity.

**Scheduler placed too many on one node** — Without spread rules, the scheduler may stack replicas on one node, so one node failure or drain removes most of them.

**Overwhelmed / latency / timeout** — With only 2 pods, each gets more requests than it can handle, answers slow down (*latency*), and some requests take so long that callers give up (a *timeout*).

**Fix 1: `minAvailable=3`** — The PDB blocks any eviction that would leave fewer than 3 pods; the drain waits until replacements are running elsewhere.

**Fix 2: TopologySpreadConstraints (max 2 per node)** — Spreads pods so that losing any one node costs at most 2 of 5. *(explained fully in "2. The Scheduler — Pod Placement" above)*

**Fix 3: PodAntiAffinity (soft)** — A *preference* to keep pods on different nodes. *(explained fully in "2. The Scheduler — Pod Placement" above)*

**Complete service outage** — Zero pods means every request fails.

</details>

```
Deployment: payment-service, 5 replicas.
No PodDisruptionBudget configured.
Kubernetes cluster upgrade: cluster operator drains nodes one by one.

kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data
  → evicts all pods from node-1
  
payment-service pods on node-1: 3 pods (cluster scheduler placed too many on one node!)
  → pods evicted simultaneously
  → 5 replicas - 3 evicted = 2 remaining (on other nodes)
  → New pods must be scheduled → takes 30 seconds
  → For 30 seconds: only 2 pods serving traffic (40% capacity)
  → Traffic spikes → 2 pods overwhelmed → latency climbs → some requests timeout

If drain was faster or more pods per node:
  All 5 pods evicted → zero pods → complete service outage.

Fix:
  1. PodDisruptionBudget: minAvailable=3 (cluster drain respects PDB)
     → Cannot evict pods if it would leave < 3 available
     → Node drain blocks until new pods are scheduled elsewhere
  
  2. TopologySpreadConstraints: spread pods across nodes (max 2 per node)
     → Drain of one node: at most 2 pods evicted → 3 remaining → service maintained
  
  3. PodAntiAffinity: prefer different nodes (soft)
     → Scheduler naturally spreads pods across nodes
```

### Scenario 2: etcd Disk Full — Complete Cluster Halt

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**etcd quota / database space exceeded** — etcd has a size cap *(explained fully in "1. etcd — The Foundation" above)*; at 2 GB it refuses all writes and returns `etcdserver: mvcc: database space exceeded`. *MVCC* = the keep-old-versions technique *(explained fully in "1. etcd — The Foundation" above)* whose old versions cause the bloat.

**Reads vs writes** — Reading (`kubectl get pods`) still works because it can be answered from the API server's cache. Writing (`kubectl apply`, creating pods, scaling) fails. The cluster "looks healthy" while silently unable to change — a dangerous, confusing state.

**Cache** — Recently read data kept in memory *(explained fully in "Importance" above)*.

**On-call / oncall** — The engineer currently responsible for responding to production problems at any hour, usually through a pager.

**Compaction / defragmentation (`defrag`)** — Compaction deletes old versions logically but leaves empty holes in the database file. *Defragmentation* rewrites the file compactly so the freed space is really returned. You need both.

**The emergency command**
`ETCDCTL_API=3 etcdctl --endpoints=... compact $(etcdctl --endpoints=... endpoint status --write-out="json" | jq '.[0].Status.header.revision')`:
- `ETCDCTL_API=3` — an *environment variable* (a named setting a program reads) selecting version 3 of the protocol.
- `--endpoints=...` — the addresses of the etcd members (`...` is a placeholder for the real list).
- `compact <revision>` — delete history older than that revision number.
- `$( ... )` — *command substitution*: run the inner command first and paste its output here.
- `--write-out="json"` — print machine-readable *JSON* (a common text format for structured data).
- `jq '.[0].Status.header.revision'` — `jq` is a tool that pulls values out of JSON; this path picks the current revision number from the first entry. So: "compact everything older than the current revision".

**Raising the quota / `--quota-backend-bytes=8589934592`** — Allows 8 GB *(explained fully in "1. etcd — The Foundation" above)* so it does not recur.

**Monitoring / `etcd_mvcc_db_total_size_in_bytes > 6Gi`** — A Prometheus alert: fire when etcd's database exceeds 6 gibibytes, which is 75 percent of an 8 GB quota. `>` means "greater than".

**Prevention / automatic compaction** — `--auto-compaction-mode=periodic --auto-compaction-retention=1h` makes etcd compact itself, keeping the last hour (`1h`) of history.

</details>

```
Production cluster. etcd default quota: 2 GB. Not monitored.
After 6 months of heavy usage: etcd DB grows to 2.0 GB.

etcd hit quota:
  All WRITE operations to API server fail: "etcdserver: mvcc: database space exceeded"
  kubectl get pods → works (reads from API server cache)
  kubectl apply → fails: "etcdserver: mvcc: database space exceeded"
  New pods cannot be created. Deployments stall. HPA cannot scale.
  
  The cluster appears to work: running pods are fine.
  But: any new deployment, config change, or scaling operation → fails.
  
  Oncall: "All writes failing, cluster appears healthy otherwise."
  
Emergency fix:
  1. Compact etcd:
     ETCDCTL_API=3 etcdctl --endpoints=... compact $(etcdctl --endpoints=... endpoint status --write-out="json" | jq '.[0].Status.header.revision')
  
  2. Defragment to reclaim space:
     ETCDCTL_API=3 etcdctl --endpoints=... defrag
  
  3. Raise quota (prevent recurrence):
     --quota-backend-bytes=8589934592  (8 GB)
  
  4. Add monitoring:
     etcd_mvcc_db_total_size_in_bytes > 6Gi → alert

Prevention:
  Set quota to 8 GB from the start.
  Alert at 75% usage (6 GB) → compact.
  Automatic compaction: --auto-compaction-mode=periodic --auto-compaction-retention=1h
```

---

## Performance Considerations

### Kubernetes API Server Scalability

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Performance / scalability** — *Performance* is how fast and efficiently something works; *scalability* is whether it keeps working well as it gets bigger (more nodes, pods, users).

**API server** — The cluster's front door *(explained fully in "Importance" above)*; every request passes through it, so it is a potential bottleneck.

**Request rate: "1,000 nodes × 1 request/10s = 100 req/s"** — *req/s* = requests per second *(throughput, explained in "6. Horizontal Pod Autoscaling (HPA)" under RPS above)*. Each node's kubelet reports status every 10-30 s; 1,000 nodes each sending one request every 10 s = 1,000 ÷ 10 = 100 requests per second of background load before any human does anything.

**kubelet status updates / watch streams** — Constant reports from nodes, plus persistent open connections from 20+ controllers *(kubelet and watch explained fully in "Kubernetes Control Plane Architecture" above)*.

**Non-mutating vs mutating requests** — *Non-mutating* requests only read (`GET`); *mutating* requests change data (create, update, delete). Writes are costlier because they go through etcd's consensus.

**`--max-requests-inflight: 400` / `--max-mutating-requests-inflight: 200`** — Flags capping how many requests of each kind the server handles at the same moment (*in flight* = started but not finished). Extra requests are rejected or queued, protecting the server from overload.

**Stateless / horizontal scaling** — A *stateless* server keeps no private data (the state lives in etcd), so you can run more identical copies behind a *load balancer* and share the work *(load balancer explained fully in "Prerequisites" above)*.

**Five-member etcd for more write throughput** — *Throughput* is how much work is done per second. The chapter says a 5-member etcd helps with write load; see the *Note* at the end of this block for a more careful reading.

**Watch cache / `--watch-cache-sizes=pods#1000`** — The API server's in-memory store of recent change events so most watchers are served without asking etcd. The flag sets the size per resource type (here 1,000 events for pods; default 100). More pods need a larger cache.

*Note:* In real clusters, more etcd members do not make writes faster — every write needs a quorum, so a 5-member cluster is normally slightly *slower* on writes than a 3-member one; its benefit is surviving two failures. The chapter's "more write throughput" is best read as "more resilience".

</details>

```
API server handles:
  - kubectl commands from developers (interactive)
  - Controller reads/watches (continuous background traffic)
  - kubelet status updates from every node (every 10-30s per node)
  
At 1,000 nodes:
  kubelet → API server: 1,000 nodes × 1 request/10s = 100 req/s just from kubelets
  Controller watches: 20+ controllers, each maintaining persistent watch streams
  
API server limits (per instance):
  --max-requests-inflight: 400 (max concurrent non-mutating requests)
  --max-mutating-requests-inflight: 200 (max concurrent mutating requests)
  
At 5,000+ nodes:
  Multiple API server instances (stateless, can be scaled horizontally)
  Load balancer in front of API servers
  etcd: scaled to 5 nodes (more write throughput)

Watch connection optimization:
  --watch-cache-sizes: in-memory cache for watch events (reduces etcd reads)
  APIServer watch cache serves most watch requests without hitting etcd
  Default: 100 objects per resource type in watch cache
  At high pod counts: increase: --watch-cache-sizes=pods#1000
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A choice where gaining one benefit costs you something else. Engineering is mostly choosing the right trade-off for your situation. The table lists each decision, its benefit, and its cost.

**Guaranteed QoS (requests = limits)** — The top quality-of-service class *(explained fully in "3. Resource Requests and Limits" above)*: predictable and evicted last, but unable to use spare capacity (no bursting) and so wasteful of headroom (*headroom* = spare room kept in reserve).

**Burstable / low requests, high limits** — Pays less reservation and may burst when the node has room, but is evicted early under pressure.

**No resource limits** — Maximum freedom, but a greedy pod can exhaust a node's memory and cause the kernel to kill other, innocent pods *(OOM explained fully in "Learning Objectives" above)*.

**`maxUnavailable=50%` vs `maxUnavailable=0`** — Percent values work like counts. 50 percent allows half the pods to be down while updating: fast but half the capacity is gone. `0` means never reduce capacity, which requires a *surge* (extra temporary pods) and is slower. *(both dials explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*

**PDB `minAvailable=replicas-1`** — At most one pod may be disrupted at a time: maximum protection, but node drains become slow since pods move one by one.

**Required node affinity** — A hard rule; if no node matches, the pod stays Pending *(explained fully in "2. The Scheduler — Pod Placement" above)*.

**Spot nodes** — Cheap (70-90 percent savings) but reclaimed on about two minutes' notice *(explained fully in "2. The Scheduler — Pod Placement" above)*.

**Aggressive Cluster Autoscaler** — Configured to add nodes quickly: faster response but a higher cloud bill *(Cluster Autoscaler explained fully in "7. Cluster Autoscaling" above)*.

**StatefulSet vs Deployment** — StatefulSet: stable identity and ordered operations, but harder to scale and slower to update; Deployment: simple and fast for stateless programs *(both explained fully above)*.

</details>

| Decision | Benefit | Cost |
|----------|---------|------|
| Resource requests = limits (Guaranteed QoS) | Predictable, never evicted | No burstability, wastes headroom |
| Low requests, high limits (Burstable) | Can burst when needed | Evicted first under pressure |
| No resource limits | Max flexibility | Risk of OOM killing other pods |
| maxUnavailable=50% rolling update | Faster deployments | 50% capacity loss during update |
| maxUnavailable=0 rolling update | Zero capacity loss | Requires surge, slower |
| PDB minAvailable=replicas-1 | Maximum protection | Node drains very slow |
| Node affinity (required) | Hard placement guarantee | Pods Pending if no matching node |
| Spot nodes | 70-90% cost savings | Pods evicted with 2-min notice |
| Cluster Autoscaler aggressive | Scales up fast | More cloud cost |
| StatefulSet vs Deployment | Stable identity, ordered ops | Harder to scale, slower updates |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Production considerations** — The practical rules that matter once real users depend on your system.

**Requests and limits / evicted / OOM** — Reserved and maximum resources, forced removal of pods, and the out-of-memory kill *(explained fully in "Learning Objectives", "Why This Matters" and "3. Resource Requests and Limits" above)*. Pods with no request are "scheduled arbitrarily" and may starve; pods with no memory limit may be evicted or killed unpredictably.

**LimitRange** — A namespace-level rule that sets default requests and limits for pods that do not declare any, plus minimum and maximum bounds. It stops people from forgetting. *(its YAML appears in "Resource Management and HPA Setup" below)*

**PodDisruptionBudget for every Deployment / `minAvailable: replicas-1`** — A habit: every production Deployment gets a PDB allowing only one pod to be down at a time *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**`minReadySeconds`** — A pod's required stay-ready time before counting as available *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*. **Oscillation** means swinging back and forth: without it, a pod flickering between ready and not-ready makes the rollout stall and restart.

**`preStop: sleep 5` / kube-proxy / load balancer** — A 5-second pause before shutdown starts so the network stops sending traffic to the dying pod *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**etcd size and latency / compaction / 75% alert** — Watch etcd's database size and response time; compaction trims history *(explained fully in "1. etcd — The Foundation" above)*. **Disk I/O latency** is how long reading or writing the disk takes (*I/O* = input/output). Over 10 ms slows the whole cluster because every change waits on etcd's disk.

**TopologySpreadConstraints vs PodAntiAffinity** — Both spread pods; `maxSkew: 1` gives an even spread without the stuck-Pending trap of *required* anti-affinity *(explained fully in "2. The Scheduler — Pod Placement" above)*.

</details>

1. **Always set both requests and limits.** Pods without requests are scheduled arbitrarily and may starve. Pods without memory limits are evicted unpredictably (or killed by OOM at any time). Use LimitRange to enforce defaults per namespace.
2. **Define a PodDisruptionBudget for every production Deployment.** Without a PDB, a node drain can terminate multiple replicas simultaneously. `minAvailable: replicas-1` is the safe default.
3. **Add `minReadySeconds` to all Deployments.** A pod that passes readiness once but then fails repeatedly will cause rolling update oscillation. `minReadySeconds: 30` catches intermittent-readiness pods.
4. **Use `preStop: sleep 5`** for all services behind a load balancer. This delays SIGTERM just long enough for endpoint removal to propagate through kube-proxy, preventing connections being sent to a terminating pod.
5. **Monitor etcd database size and latency.** Set alert at 75% of quota. Enable automatic compaction. etcd disk I/O latency > 10ms causes API server slowness across the entire cluster.
6. **TopologySpreadConstraints over PodAntiAffinity for most use cases.** `maxSkew: 1` across zones guarantees even distribution without the "stuck Pending" risk of required anti-affinity.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mistake (beginner)** — A common error made by people new to a technology; listing them helps you skip them.

**`resource.requests.memory` too low / 2 GB vs 256 MB** — The request is what is reserved at scheduling time; if actual need is far higher, the program is killed for exceeding its memory limit (OOMKilled) soon after it starts *(explained fully in "3. Resource Requests and Limits" above)*. The remedy is to run the VPA in `"Off"` mode (recommend only) to learn real usage first *(VPA explained fully in "3. Resource Requests and Limits" above)*.

**`requiredDuringScheduling` anti-affinity with replicas > zones** — A hard rule "different zone for each copy" is impossible when copies outnumber zones, so the extra pod stays Pending *(explained fully in "2. The Scheduler — Pod Placement" above)*. `>` means "greater than". Use `preferredDuringScheduling` instead.

**Not handling SIGTERM** — Many programs exit at once when told to stop, dropping requests in progress *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*. Always add a graceful shutdown.

**Same endpoint for liveness and readiness** — The two probes answer different questions *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*. Liveness should be conservative (restart only truly stuck programs); readiness should be accurate. Use different paths and thresholds. A *threshold* is the number of failures tolerated before acting.

</details>

1. **Setting `resource.requests.memory` too low relative to actual usage.** The scheduler places the pod, but the container immediately gets OOMKilled because it needs 2 GB but requested 256 MB. Use VPA in "Off" mode to discover actual usage before setting requests.
2. **Using `requiredDuringScheduling` anti-affinity with replicas > number of nodes/zones.** If you have 2 zones and require pods in different zones: 3 replicas → third pod is permanently Pending. Use `preferredDuringScheduling`.
3. **Not handling SIGTERM in the application.** Default behavior in many frameworks: catch SIGTERM, immediately exit. Any in-flight requests are dropped. Always implement graceful shutdown.
4. **Pointing livenessProbe and readinessProbe to the same endpoint with the same thresholds.** Liveness should be very conservative (only restart truly deadlocked pods). Readiness should be accurate (reflect actual ability to serve). Different paths, different thresholds.

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior engineer** — An experienced engineer. Even experts make subtle mistakes; these are less obvious than beginner ones.

**HPA with `averageUtilization` and CPU requests** — HPA's utilization is *a percentage of the request* *(explained fully in "6. Horizontal Pod Autoscaling (HPA)" above)*. If the request is 100m but the pod normally uses 500m (`m` = millicores, explained in "3. Resource Requests and Limits"), the HPA computes 500 percent and scales wildly. Set requests near real average use.

**Ad-hoc `kubectl apply` / audit / state drift** — *Ad-hoc* = one-off, done by hand. *Audit* means keeping a trustworthy record of who changed what. *State drift* is when environments (staging vs production) gradually differ because of untracked manual changes.

**GitOps / Git / ArgoCD / Flux** — **Git** is the standard tool for storing and tracking every version of text files such as configuration, recording who changed what and when. **GitOps** means the cluster's desired state lives in Git, and a tool automatically makes the cluster match it. **ArgoCD** and **Flux** are two popular such tools. Benefits: every change is reviewed, recorded, repeatable, and reversible.

**DaemonSets / non-evictable pods / undrainable** — A *DaemonSet* runs one pod on every node and its pods are not moved by drains. A pod with a strict PDB that cannot be disrupted also blocks drains. The Cluster Autoscaler then marks the node *undrainable* and never removes it, so the cluster never shrinks and the cloud bill stays high.

**Cloud bill** — Cloud providers charge for each node every hour, so idle nodes cost money.

**etcd sharing a disk / fsync** — etcd must call *fsync* — an instruction that forces data from memory onto the physical disk and waits for confirmation — on every write. If the disk is also busy with image downloads and log files, those waits grow: etcd slows, then the API server, then every controller. That is a *cascade* (one slowdown triggering the next). *(NVMe explained fully in "1. etcd — The Foundation" above)*

</details>

1. **Using HPA with `averageUtilization` CPU without knowing what "requests" are set to.** HPA measures CPU utilization as a percentage of `requests.cpu`. If requests is set to 100m but the pod normally uses 500m: HPA thinks utilization is 500%, scales wildly. Set requests to actual average CPU usage.
2. **Using `kubectl apply` for production changes without GitOps.** Ad-hoc kubectl applies to production are unaudited, unrepeatable, and create state drift between environments. Use ArgoCD or Flux for GitOps — all changes via Git, automatically applied.
3. **Cluster Autoscaler with nodes that have non-evictable pods (DaemonSets or pods without PDB).** CA cannot drain a node if it contains pods that cannot be evicted. CA shows those nodes as "undrainable" → cluster never scales down → unexpectedly high cloud bill.
4. **etcd nodes sharing disk with other workloads.** etcd is extremely sensitive to disk latency (fsync). If etcd shares a disk with container image pulls, log writes, or other I/O: etcd latency spikes → API server latency spikes → controllers slow down → cascade. etcd must have a dedicated disk (NVMe preferred).

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design that is not a bug yet but usually leads to trouble, like a smell hinting at rotten food.

**Pods with no requests/limits → eviction lottery** — Without declared resources, the pod is BestEffort *(explained fully in "3. Resource Requests and Limits" above)*: first to be removed under pressure, with an unpredictable victim. *Chaos* is unpredictable placement.

**No PodDisruptionBudgets** — Drains can remove all replicas at once *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**Single-node etcd** — One etcd copy means one failure destroys the cluster's records. Use 3 or 5 *(explained fully in "1. etcd — The Foundation" above)*.

**One namespace for everything / blast radius** — Namespaces separate teams for permissions and quotas *(explained fully in "4. Kubernetes Networking" above)*. With one namespace there is no isolation. *Blast radius* means how much is damaged when one thing goes wrong.

**`cluster-admin` bound to a pod ServiceAccount** — A compromised pod owns the entire cluster *(explained fully in "8. RBAC and Security" above)*.

**Ingress with no rate limiting or WAF** — *Rate limiting* caps requests per client per time; a *WAF (Web Application Firewall)* blocks malicious web requests such as common attacks. Without them the site is exposed to **DDoS** (Distributed Denial of Service: a flood of traffic from many machines to knock it offline) and **scraping** (automatically copying content or data in bulk). *(Ingress explained fully in "4. Kubernetes Networking" above)*

**No topology spread for stateless services** — All replicas on one node means one node failure takes the service down *(explained fully in "2. The Scheduler — Pod Placement" above)*.

**HPA `minReplicas=1` / scale-to-zero / cold start** — With only one pod at minimum, load spikes hit one pod while new ones start. A *cold start* is the delay of starting a new copy from nothing (scheduling, image download, program start-up). *Scale-to-zero* means running no copies when idle; the first request must wait for a cold start.

</details>

- **Pods with no resource requests or limits** → eviction lottery and scheduling chaos
- **No PodDisruptionBudgets** → node drains kill multiple replicas simultaneously → outage
- **Single-node etcd** → etcd failure = complete cluster failure
- **All pods in a single namespace** → no RBAC isolation, all pods share the same blast radius
- **`cluster-admin` ClusterRole bound to a pod ServiceAccount** → compromised pod owns the entire cluster
- **Ingress with no rate limiting or WAF** → exposed to DDoS and scraping attacks
- **No topology spread for stateless services** → all replicas on the same node → single node failure = service outage
- **HPA minReplicas=1** → scale-to-zero problem: at minReplicas=1, cold starts affect all traffic

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal Engineer / perspective** — The most senior engineering level *(explained fully in "Importance" above)*; "perspective" is the way such a person frames problems: through failure, cost, and organizational impact.

**Organizational contract** — An unwritten agreement between teams about how things work. By running on Kubernetes, teams agree to a set of habits.

**Declarative compute needs / stateless / re-schedulable** — Describe what you need rather than how *(explained fully in "Intuition" above)*; design programs to keep no local irreplaceable data *(explained fully in "StatefulSets — For Stateful Workloads" above)* so a pod can be killed and started elsewhere.

**Handle SIGTERM / availability requirements / affinity** — SIGTERM is the polite "please stop" message a pod gets before removal; the program must finish its work and exit cleanly. *Availability* is the fraction of time a service works, and the PDB, replica count, and affinity rules are how a team declares what it needs. *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" and "2. The Scheduler — Pod Placement" above)*

**Eventual consistency in state management** — Changes take a moment to reach every component *(explained fully in "Importance" and "Mental Model" above)*.

**Node goes down / lose the service** — A node failure should never kill a service; if it does, replicas are too few or stacked on one node.

**Cluster upgrade requires node drains** — Every upgrade drains nodes *(explained fully in "Scenario 1: Rolling Update Outage from Missing PDB" above)*, so missing PDBs or graceful shutdown make every upgrade risky.

**Cold-start time** — Total time to go from nothing to serving: *cluster scale-up (new node, minutes) + pod scheduling + image pull + startup probe + readiness probe*. A **startup probe** is a third health check that gives a slow-starting program extra time before liveness checks begin. If a traffic spike lasts less than this total, scaling cannot help in time.

**Noisy neighbour / ResourceQuota** — A *noisy neighbour* is a workload that hogs shared resources and hurts others. A **ResourceQuota** caps a namespace's total CPU, memory, and object counts *(YAML shown in "Resource Management and HPA Setup" below)*.

**Who has access — `kubectl exec`, `port-forward`, read secrets** — `exec` opens a shell in a running container (like SSH, a remote login to a server). `port-forward` tunnels a local port to a pod. Both bypass normal protections, so RBAC must restrict them *(RBAC explained fully in "8. RBAC and Security" above)*.

**Multi-tenancy** — Several independent groups (*tenants*) sharing one cluster. *Untrusted* tenants cannot safely share a cluster because a Linux kernel flaw can break the walls between containers *(kernel explained in "Why This Matters" above)*, and they all share the API server and etcd.

**NetworkPolicy / PodSecurity** — A *NetworkPolicy* is a firewall rule stating which pods may talk to which. *PodSecurity* is the restricted-profile enforcement *(explained fully in "8. RBAC and Security" above)*. Both support namespace isolation among *trusted* teams.

**Separate clusters per team** — The strongest isolation: each team's own control plane and nodes.

</details>

Kubernetes is not just an infrastructure tool — it is an organizational contract. When a team runs on Kubernetes, they are agreeing to:
- Express their compute needs declaratively (resource requests/limits)
- Design their services to be stateless and re-schedulable
- Handle SIGTERM gracefully (their pods may be evicted at any time)
- Define their availability requirements (PDB, replicas, affinity)
- Accept eventual consistency in state management (reconciliation loops take time)

**The Principal Engineer's Kubernetes questions:**

1. **What happens when this node goes down?** If the answer is "we lose the service," the workload is not properly distributed (missing anti-affinity, insufficient replicas, PDB not configured).

2. **What happens when the cluster is upgraded?** Every Kubernetes cluster upgrade requires node drains. If workloads don't have PDBs and proper graceful shutdown, every cluster upgrade is a production risk.

3. **How long does it take to go from 0 to full capacity after a cold start?** Cluster scale-up + pod scheduling + image pull + startup probe + readiness probe = total cold-start time. For traffic spikes, this must be < the time the spike lasts.

4. **Can a single team's misbehaving workload take down another team's service?** Without namespace-level resource quotas, a batch job with no resource limits can starve the payment service. ResourceQuota per namespace is essential for multi-team clusters.

5. **Who has access to the production cluster and what can they do?** `kubectl exec` into a production pod is as powerful as SSH into a production server. RBAC must restrict who can exec, port-forward, read secrets, or apply changes to production namespaces.

**Multi-tenancy in Kubernetes (hard problem):**
True multi-tenancy (untrusted teams on the same cluster) is very difficult in Kubernetes:
- Linux kernel vulnerabilities can break container isolation
- Shared control plane (API server, etcd) — a noisy namespace can impact API server
- Recommended: separate clusters per team for high-security workloads; namespace isolation + ResourceQuota + NetworkPolicy + PodSecurity for trusted teams

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or checklist where engineers examine a design for weaknesses before problems reach users. These ten questions are a checklist; each tests one idea from the chapter.

**Node failure survival (Q1)** — Does the service keep running if a computer dies? It should, through replicas on different nodes and automatic rescheduling.

**PDBs defined (Q2)** — Does every production service have a Pod Disruption Budget, the rule that stops maintenance from removing too many copies at once? *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*

**Requests and limits accurate (Q3)** — Based on *profiled* usage. *Profiling* means measuring a program's real CPU and memory use under load.

**Spread across zones (Q4)** — TopologySpreadConstraints / anti-affinity, so that losing a whole zone does not take down the service *(explained fully in "2. The Scheduler — Pod Placement" above)*.

**Graceful SIGTERM and `preStop: sleep` (Q5)** — Does each program finish its in-progress requests when asked to stop, and is there a short pause before shutdown so traffic stops arriving first? *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*

**etcd size / compaction / 75% alert (Q6)** — Is the cluster database's size watched, is old history trimmed automatically, and does an alert fire before the 2 GB (or raised) quota fills up? *(explained fully in "1. etcd — The Foundation" above)*

**Namespace ResourceQuotas / noisy neighbour (Q7)** — A *namespace* is a named partition of the cluster, a *ResourceQuota* caps its total CPU and memory, and a *noisy neighbour* is a workload that hogs shared resources. Per-team caps stop one team from starving another *(explained fully in "Principal Engineer Perspective" above)*.

**Least privilege RBAC (Q8)** — Does every pod's identity hold only the permissions it needs? Does any pod hold the all-powerful `cluster-admin` role? *(explained fully in "8. RBAC and Security" above)*

**Cluster upgrade process / staging (Q9)** — *Staging* is a copy of production used for rehearsal. Test upgrades there first, because upgrades are risky.

**Cluster autoscaling and spot nodes (Q10)** — Does the cluster add and remove whole nodes by itself, and do non-critical programs run on cheaper, reclaimable *spot* nodes? *(explained fully in "7. Cluster Autoscaling" above)*

</details>

1. What happens to the service when one cluster node fails? Does it survive automatically?
2. Are PodDisruptionBudgets defined for all production services?
3. Are resource requests and limits set for every container? Are they accurate (based on profiled usage)?
4. Are TopologySpreadConstraints or pod anti-affinity configured to distribute pods across zones?
5. Does every service handle SIGTERM gracefully? Is `preStop: sleep` configured?
6. What is the etcd database size? Is compaction enabled? Is there an alert at 75% quota?
7. Are namespace-level ResourceQuotas defined to prevent noisy neighbor problems?
8. Is RBAC applied with least privilege? Do any pods have cluster-admin ClusterRole?
9. What is the cluster upgrade process? Is it tested in staging before production?
10. Is cluster autoscaling configured? Are spot nodes used for non-critical workloads?

---

## Visual / Animation Specification

### Animation 1: Reconciliation Loop — Self-Healing

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description of an animated diagram that a designer or programmer will build later. It says what appears on screen at each step. Nothing here is code; it is a storyboard.

**Panel** — One boxed area of the screen. This animation has four: *Desired State (etcd)* (the blueprint in the cluster database), *ReplicaSet Controller* (the loop that compares), *Actual State (nodes)* (what is really running), and *Actions* (what the controller does).

**Desired vs actual state / ReplicaSet controller** — The target and the reality, and the loop that closes the gap between them *(explained fully in "Learning Objectives" and "Mental Model" above)*.

**Pod / node** — One running copy of a program, and the computer it runs on *(explained fully in "Importance" above)*. `pod-1✅` means pod-1 is healthy (the tick mark is just a visual symbol).

**Node crash** — A computer suddenly dying (power loss, hardware fault). Pods on it vanish, so actual drops from 3 to 2.

**Steps 1-4 (normal → failure → action → recovered)** — The story: all fine; a node dies; the controller creates a replacement through the API server, the scheduler picks a node, and the kubelet starts it; all fine again with the replacement named `pod-4`. *(API server, scheduler, kubelet explained fully in "Importance" and "Kubernetes Control Plane Architecture" above)* Notice the new pod gets a new name; pods are replaceable, not repaired.

**`3 == 3` / `2 < 3`** — Comparisons: `==` asks "are these equal?" and `<` means "less than". The controller's whole logic is this comparison.

**Timeline (~45 seconds)** — A strip showing elapsed time from crash to recovery: noticing the failure, scheduling, pulling the image, starting, and passing readiness. About 45 seconds is typical; slower if the image is large or a new node is needed.

**Caption: "observe → compare → act"** — The three-word summary of any control loop *(explained fully in "Mental Model" above)*.

</details>

**Four panels: Desired State (etcd), ReplicaSet Controller, Actual State (nodes), Actions.**

**Step 1 (normal):** Desired = 3 pods. Actual = [pod-1✅, pod-2✅, pod-3✅]. Controller: "3 == 3, no action."

**Step 2 (failure):** Node crash. pod-3 disappears. Actual = [pod-1✅, pod-2✅]. Controller: "2 < 3, need to create 1 pod."

**Step 3 (action):** Controller sends "Create pod" to API server → Scheduler picks node → kubelet starts pod.

**Step 4 (recovered):** Actual = [pod-1✅, pod-2✅, pod-4✅ (new)]. Controller: "3 == 3, no action."

**Total time shown on timeline: ~45 seconds from crash to recovery.**

**Caption:** "Kubernetes: observe → compare → act. Continuously. No human intervention."

### Animation 2: Rolling Update with and without PDB

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Side-by-side comparison** — The screen is split: the left half shows what happens without protection and the right half with it, so the difference is obvious.

**Rolling update / node drain** — A *rolling update* is gradual replacement of pods *(explained fully in "Learning Objectives" above)*. A *node drain* is the planned removal of every pod from one node *(explained fully in "Scenario 1: Rolling Update Outage from Missing PDB" above)*.
- *Note:* despite the title, what the animation actually shows is a node drain during maintenance, the case a PDB protects against; a rolling update's own pace is governed by `maxUnavailable` and `maxSurge`.

**PDB (`minAvailable=3`)** — The rule "at least three pods must stay available" *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**Green circle / blink red / disappear** — Visual shorthand: green = healthy pod; red blinking = pod being evicted; gone = terminated.

**Capacity / latency spike** — *Capacity* is how much traffic the remaining pods can handle (here "60% capacity gone": 3 of 5 removed). A *latency spike* is a sudden jump in response time because too few pods serve the traffic *(latency explained fully in "1. etcd — The Foundation" above)*.

**"Drain blocks"** — With a PDB the drain command waits instead of removing everything: "4/5 available, minimum 3 required. Safe to evict 1."

**Always ≥ 4 pods available** — `≥` means "greater than or equal to". After evicting one, the cluster starts a replacement elsewhere before the next eviction proceeds.

</details>

**Left side (without PDB):** 5 pods shown as green circles. Node drain starts: 3 pods on the drained node blink red simultaneously and disappear. 2 green circles remain. Red warning: "60% capacity gone. Latency spike."

**Right side (with PDB: minAvailable=3):** Same drain starts. 1 pod blinks red (drain blocks). "PDB: 4/5 available, minimum 3 required. Safe to evict 1." That pod disappears. Immediately: new pod appears green on another node. Now 5 pods again. Next pod evicted. Process continues: always ≥ 4 pods available.

**Caption:** "Without PDB: 3 pods evicted simultaneously. With PDB: 1 at a time, always ≥ 3 available."

---

## Hands-On Tutorial

### Resource Management and HPA Setup

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Tutorial / hands-on** — A step-by-step lab where you type the commands and see the results yourself.

**ResourceQuota** — A namespace-level cap on the *total* resources all its pods may use together *(namespace explained fully in "4. Kubernetes Networking" above)*. Fields under `spec.hard`:
- `requests.cpu: "50"` — all pods' CPU requests together may not exceed 50 cores *(requests and cores explained fully in "3. Resource Requests and Limits" above)*. Quotes around "50" make it text; Kubernetes reads it as a number.
- `requests.memory: 100Gi` — total memory requests ≤ 100 gibibytes.
- `limits.cpu: "100"`, `limits.memory: 200Gi` — total limits.
- `pods: "200"` — at most 200 pods in the namespace.
- `persistentvolumeclaims: "20"` — at most 20 durable-storage claims *(PVC explained fully in "2. The Scheduler — Pod Placement" above)*.
- `hard` means the limits are enforced strictly: anything over is rejected.

**LimitRange** — Supplies *defaults* for containers that did not declare requests and limits, and enforces per-container minimum and maximum:
- `type: Container` — applies per container.
- `default` — the limit given when none was set (`cpu: 500m` = half a core, `memory: 512Mi`).
- `defaultRequest` — the request given when none was set (`100m`, `128Mi`).
- `max` / `min` — no container may ask for more than 4 cores / 8 Gi, or less than 50m / 64Mi.

**`---` between YAML documents** — Separates two objects in one file *(explained fully in "8. RBAC and Security" above)*.

**Deploy commands** — `kubectl apply -f deployment.yaml` and `kubectl apply -f hpa.yaml` create the Deployment and its autoscaler *(explained fully in "Intuition" and "6. Horizontal Pod Autoscaling (HPA)" above)*.

**Load generator command**
`kubectl run load-generator --image=busybox -it --rm -- /bin/sh -c "while true; do wget -q -O- http://payment-service/health; done"`:
- `kubectl run load-generator` — start a temporary pod named `load-generator`.
- `--image=busybox` — use the *busybox* image, a tiny toolbox of basic Linux commands.
- `-it` — interactive terminal *(explained fully in "Diagnosing a CrashLoopBackOff" above)*.
- `--rm` — delete the pod when it exits, leaving no litter.
- `--` — the end of kubectl's options; what follows runs inside the pod.
- `/bin/sh -c "..."` — start a shell and run the quoted text.
- `while true; do ...; done` — a *loop* that repeats forever (`true` is always true).
- `wget -q -O- http://payment-service/health` — `wget` downloads a web page; `-q` is quiet; `-O-` prints the result instead of saving a file; the URL is the service's health page, reached by its Service name *(DNS naming explained fully in "4. Kubernetes Networking" above)*.
Together: hammer the service with requests to create load.

**`kubectl get hpa payment-service-hpa -w`** — Shows the autoscaler's status; `-w` (*watch*) keeps the command running and prints a new line on every change.

**Output columns** — `NAME`, `REFERENCE` (what it scales), `TARGETS` (`87%/60%` = current CPU 87 percent of requests versus a 60 percent goal), `MINPODS`/`MAXPODS` (floor and ceiling), `REPLICAS` (current copies). The sequence shows 3 → 5 pods as the load rises, then the percentage falling toward the goal and stabilising ("stable").

**`kubectl top pods` / `kubectl top nodes`** — Print current CPU and memory use per pod or node. *(These need the **Metrics Server** add-on installed, a small component that collects live usage figures; also what the HPA uses.)*

**`kubectl describe vpa ...`** — Shows the VPA's size recommendations *(explained fully in "3. Resource Requests and Limits" above)*.

</details>

```yaml
# 1. Set ResourceQuota for namespace (limit total resource consumption):
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "50"       # total CPU requests across all pods
    requests.memory: 100Gi  # total memory requests
    limits.cpu: "100"
    limits.memory: 200Gi
    pods: "200"              # max 200 pods in namespace
    persistentvolumeclaims: "20"
---
# 2. Set LimitRange (default requests/limits for pods without explicit values):
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: production
spec:
  limits:
    - type: Container
      default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      max:
        cpu: "4"
        memory: 8Gi
      min:
        cpu: 50m
        memory: 64Mi
```

```bash
# Deploy a service with HPA:
kubectl apply -f deployment.yaml
kubectl apply -f hpa.yaml

# Generate load and watch HPA scale:
kubectl run load-generator --image=busybox -it --rm -- \
  /bin/sh -c "while true; do wget -q -O- http://payment-service/health; done"

# Watch HPA in action:
kubectl get hpa payment-service-hpa -w
# NAME                    REFERENCE                    TARGETS    MINPODS  MAXPODS  REPLICAS
# payment-service-hpa     Deployment/payment-service   87%/60%    3        50       3
# payment-service-hpa     Deployment/payment-service   87%/60%    3        50       5
# payment-service-hpa     Deployment/payment-service   62%/60%    3        50       5
# payment-service-hpa     Deployment/payment-service   55%/60%    3        50       5 (stable)

# Check top resources:
kubectl top pods -n production
kubectl top nodes

# Check VPA recommendations (if deployed):
kubectl describe vpa payment-service-vpa -n production
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Exercise** — A practice question. Try it on paper before reading the solutions.

**Conceptual / architecture / quantitative questions** — *Conceptual* checks understanding of ideas; *architecture* asks you to design a system; *quantitative* needs arithmetic.

**Reconciliation loop / desired vs actual state / ReplicaSet controller (Q1)** — The compare-and-fix loop *(explained fully in "Learning Objectives" and "Mental Model" above)*.

**Requests vs limits and what happens at each (Q2)** — Reserved versus maximum; CPU over the limit is throttled, memory over the limit is killed *(explained fully in "3. Resource Requests and Limits" above)*.

**QoS classes and eviction order (Q3)** — Guaranteed, Burstable, BestEffort; evicted last, middle, first *(explained fully in "3. Resource Requests and Limits" above)*. *Node pressure* means a node running short of memory or disk.

**PodDisruptionBudget — what it controls and what it does NOT protect against (Q4)** — It limits *voluntary* disruptions like drains and upgrades; it cannot stop hardware failure or crashes *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**SIGTERM handling (Q5)** — The polite stop signal and graceful shutdown versus being force-killed after the grace period *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**Rollout configuration (Q6)** — A *rollout* is one deployment of a new version. Design `replicas`, `maxUnavailable`, `maxSurge`, a PDB, and spread rules. **Availability zone** = separate data-centre building in a region *(explained fully in "2. The Scheduler — Pod Placement" above)*. With 10 replicas needing at least 8 available: `maxUnavailable` can be at most 2 and the PDB `minAvailable: 8`.

**Traffic spike / Pending pods / three most likely causes (Q7)** — A *traffic spike* is a sudden surge of requests. Candidate causes: not enough free resources, taints or affinity rules that no node satisfies, or storage that cannot be bound *(all explained fully in "Diagnosing Pending Pods" above)*. *Diagnose* by `kubectl describe pod` events.

**Multi-tenant / fair share (Q8)** — Several teams share one cluster *(explained fully in "Principal Engineer Perspective" above)*; **fair share** means no team may take more than its allotted portion, enforced with ResourceQuota *(explained fully in "Resource Management and HPA Setup" above)*, namespaces, and scoped RBAC. *Scoped* means limited to one team's namespace.

**Rolling update sequence (Q9)** — `maxUnavailable: 1`, `maxSurge: 1` with 5 replicas *(both explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*. "Draw" means write out the pod counts step by step.

**HPA target computation (Q10)** — `averageUtilization: 70` with 8 pods at 90 percent; use `ceil(current × (observed ÷ target))` and respect `minReplicas` *(formula and `ceil` explained fully in "6. Horizontal Pod Autoscaling (HPA)" above)*.

</details>

**Conceptual:**
1. Explain the Kubernetes reconciliation loop. What is "desired state" vs "actual state"? Give an example of how a ReplicaSet controller uses this model.
2. What is the difference between resource `requests` and `limits` for CPU and memory? What happens when a container exceeds each?
3. Explain the three Kubernetes QoS classes (Guaranteed, Burstable, BestEffort). How is each class determined, and in what order are pods evicted under node pressure?
4. What is a PodDisruptionBudget? What specific operations does it control? What does it NOT protect against?
5. What happens to a pod when it receives SIGTERM? What happens if the application does not handle SIGTERM?

**Architecture:**
6. Design the complete rollout configuration for a payment service with 10 replicas, which must maintain at least 8 replicas available during deployments and cluster upgrades, spread evenly across 3 availability zones.
7. Your cluster has 100 pods using approximately 50% of available CPU. Suddenly 50 new pods are scheduled (a traffic spike) and 30 stay Pending. What are the three most likely causes, and how would you diagnose each?
8. Design a multi-tenant Kubernetes cluster for 5 engineering teams, each with their own namespace. Each team should have isolated resources, scoped RBAC, and be prevented from consuming more than their fair share of cluster resources.

**Quantitative:**
9. A Deployment has 5 replicas, `maxUnavailable: 1`, `maxSurge: 1`. How many total pods exist at each step of a rolling update? Draw the full sequence.
10. An HPA is configured with `averageUtilization: 70` for CPU. Currently: 8 pods, CPU utilization = 90%. Calculate the target replica count. Then the load drops and utilization = 25%. Calculate the new target, accounting for the fact that HPA won't scale below `minReplicas: 5`.

---

## Solutions

### Exercise 9 (Rolling Update Sequence)

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Rolling update arithmetic** — Counting pods at every step of an upgrade.

**`maxUnavailable=1`** — At most one pod may be missing. With 5 replicas the *minimum available* is 5 − 1 = 4 *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**`maxSurge=1`** — At most one extra pod. Maximum total pods = 5 + 1 = 6.

**v1 / v2** — Old and new versions; `5v1 + 1v2` means five old pods plus one new pod (6 total).

**"Wait for v2 to be Ready"** — A new pod gets traffic only after passing its readiness check, so capacity never dips under 4 available *(readiness explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**Pattern: alternates between 5 and 6** — Create one new pod (6 total), then terminate one old pod (back to 5), repeating five times until `0v1 + 5v2`.

**Surge** — The temporary extra pod beyond the desired count.

</details>

Initial: 5 v1 pods. maxUnavailable=1, maxSurge=1.
- **Start:** 5 v1. Target: 5 v2. `maxUnavailable=1` → minimum available = 4. `maxSurge=1` → max total = 6.
- **Step 1:** Create 1 v2 pod. Total: 5v1 + 1v2 = **6 pods** (surge). Wait for v2 to be Ready.
- **Step 2:** Terminate 1 v1. Total: 4v1 + 1v2 = **5 pods**.
- **Step 3:** Create 1 v2. Total: 4v1 + 2v2 = **6 pods**. Wait for v2 ready. Terminate 1 v1.
- **Step 4:** 3v1 + 2v2 = **5 pods**. Create 1 v2. 3v1 + 3v2 = **6 pods**. Terminate 1 v1.
- **Step 5:** 2v1 + 3v2 = **5 pods**. Create 1 v2. 2v1 + 4v2 = **6 pods**. Terminate 1 v1.
- **Step 6:** 1v1 + 4v2 = **5 pods**. Create 1 v2. 1v1 + 5v2 = **6 pods**. Terminate 1 v1.
- **Done:** 0v1 + 5v2 = **5 pods**.

Pattern: alternates between 5 and 6 total pods. Never below 4 available (maxUnavailable=1).

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**HPA scaling formula** — `desiredReplicas = ceil(currentReplicas × (currentUtilization / target))`. *(explained fully in "6. Horizontal Pod Autoscaling (HPA)" above)*

**`ceil`** — Round up to the next whole number: ceil(10.28) = 11 because you cannot run a fraction of a pod.

**Scale-up calculation** — 8 pods at 90 percent against a 70 percent target: 90/70 = 1.286; 8 × 1.286 = 10.28; rounded up = **11 replicas**.

**Scale-down calculation** — 8 pods at 25 percent: 25/70 = 0.357; 8 × 0.357 = 2.857; rounded up = 3. But `minReplicas: 5` sets a floor, so the answer is **5**. *(`minReplicas` explained fully in "6. Horizontal Pod Autoscaling (HPA)" above)*

**Stabilization window** — A waiting time before the HPA acts on a lower recommendation (default 300 seconds = 5 minutes) so the number of pods does not flap *(explained fully in "6. Horizontal Pod Autoscaling (HPA)" above)*.

</details>

**Scale up:**
`desiredReplicas = ceil(8 × (90/70)) = ceil(8 × 1.286) = ceil(10.28) = **11 replicas**`

**Scale down:**
`desiredReplicas = ceil(8 × (25/70)) = ceil(8 × 0.357) = ceil(2.857) = **3 replicas**`
But minReplicas=5, so actual target = **5 replicas** (HPA respects minReplicas floor).
Additionally: scale-down stabilization window (default 300s) delays the reduction.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question** — A question hiring managers ask to test understanding. The lists are grouped by seniority; practise answering aloud.

**Kubernetes and the problem it solves** — Running containers by hand means you start, stop, place, and restart each one yourself, on each computer. Kubernetes automates all of it *(Kubernetes and container explained fully in "Difficulty" and "Importance" above)*.

**Running containers directly** — Using the container runtime (such as Docker) on one machine: no scheduling across machines, no self-healing, no rolling updates, no built-in service discovery.

**Pod / Deployment / Service** — A pod is one or more containers running together; a Deployment keeps N copies of a pod running and upgrades them; a Service gives them one stable address *(explained fully in "Importance", "Mental Model" and "Learning Objectives" above)*.

**Liveness probe vs readiness probe** — Liveness: "are you stuck? restart if so." Readiness: "can you take traffic right now? remove from rotation if not." *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*

</details>

- What is Kubernetes? What problem does it solve compared to running containers directly?
- What is a Pod? What is a Deployment? What is a Service?
- What is the difference between a liveness probe and a readiness probe?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Senior-level questions** — Tests of working knowledge: not only "what is it" but "how does it behave and why".

**How the scheduler decides** — Filter out nodes that cannot host the pod (not enough free resources, wrong labels, taints), score the rest on preferences, and bind the pod to the winner *(explained fully in "2. The Scheduler — Pod Placement" above)*.

**`requests` vs `limits` / memory over the limit** — Reserve versus ceiling; going over a memory limit gets the container killed (OOMKilled) *(explained fully in "3. Resource Requests and Limits" above)*.

**PodDisruptionBudget and when to use it** — Whenever you must keep a minimum number of copies during maintenance, which is every production service *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**"Walk through what happens when you run `kubectl apply -f deployment.yaml`"** — A classic question. The chain: kubectl sends the file to the API server; the API server validates and stores it in etcd; the Deployment controller creates a ReplicaSet; the ReplicaSet controller creates pods; the scheduler binds them to nodes; each node's kubelet starts the containers *(each step explained fully in "The Reconciliation Loop" and "How kubectl apply Works — Server-Side Apply" above)*.

</details>

- Explain the Kubernetes scheduler: how does it decide which node a pod goes to?
- What is the difference between `requests` and `limits`? What happens when a pod exceeds its memory limit?
- What is a PodDisruptionBudget and when would you use it?
- Walk through what happens when you run `kubectl apply -f deployment.yaml`.

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Staff engineer** — A level above senior; expected to design solutions across teams and handle trade-offs for whole systems.

**Resource management strategy for 100 microservices across 10 teams** — A design question about preventing one team starving another. Typical answer: per-namespace ResourceQuota and LimitRange, mandatory requests and limits, QoS planning, PDBs, and scoped RBAC *(each explained fully in "Resource Management and HPA Setup" and "8. RBAC and Security" above; microservice in "Importance")*.

**Self-healing and its limits** — Reconciliation repairs *state* problems but cannot fix wrong blueprints, bad code, or exhausted capacity; it is also not instant (eventual) *(explained fully in "Mental Model" above)*.

**Deployment stuck in rolling update / CrashLoopBackOff / diagnosis commands** — Walk through `kubectl get pods`, `describe`, `logs --previous`, and events *(explained fully in "Diagnosing a CrashLoopBackOff" above)*. A rollout is *stuck* when new pods never become ready, so it cannot continue.

**HPA and misconfigured CPU requests** — HPA's percentages are relative to requests, so a wrong request makes it over- or under-scale *(explained fully in "Common Senior Engineer Mistakes" above)*.

</details>

- Design the resource management strategy for a cluster running 100 microservices across 10 teams. How do you prevent one team's workload from starving another's?
- Explain how the Kubernetes reconciliation loop enables self-healing. What are the limits of this approach?
- A deployment is stuck in a rolling update with pods in CrashLoopBackOff. Walk through your diagnosis and the commands you run.
- How does Kubernetes HPA work? What are the pitfalls of misconfigured CPU requests when using HPA?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Principal-level questions** — Open-ended, large-scale design problems where there is no single right answer; you are judged on reasoning, trade-offs, and risk awareness.

**Global platform / region / multi-region traffic** — A *region* is a geographic area with several data centres (zones). *Multi-region* means running in several areas of the world, so users are served nearby and a whole-region outage is survivable. Steering users to the closest healthy region is done with DNS-based or global load balancing *(DNS and load balancers explained fully in "Prerequisites" above)*. The question asks about 500 services, 5 regions, and 10,000 pods.

**Control plane HA / etcd sizing** — Running 3 or 5 etcd members and several API servers so the management brain survives failures; sizing means choosing disk, memory, and member count *(explained fully in "1. etcd — The Foundation" and "Kubernetes API Server Scalability" above)*.

**Cluster upgrade strategy / PDB audit / node drain sequence / rollback plan** — Upgrading Kubernetes without user impact: check that every service has a PDB (*audit*), upgrade and drain nodes one at a time, and prepare a way to go back (*rollback* = return to the previous working version) if something breaks, while watching *monitoring* (live dashboards and alerts) *(drain and PDB explained fully in "Scenario 1: Rolling Update Outage from Missing PDB" above)*.

**Weekend upgrade / zero production impact** — Choose a quiet time and make the procedure safe enough that users notice nothing.

**Eventual consistency scenarios** — Examples of lag: a Service still sending traffic to a terminating pod for a few hundred milliseconds, an HPA acting on stale metrics, a scheduler placing pods on a node whose capacity has just changed, and watch events arriving late. Mitigations include `preStop` delays, stabilization windows, and retries *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" and "6. Horizontal Pod Autoscaling (HPA)" above; eventual consistency in "Importance")*.

</details>

- Design the Kubernetes cluster architecture for a global platform: 500 services, 5 regions, 10,000 pods. Address: control plane HA, etcd sizing, multi-region traffic, cluster upgrade strategy.
- A cluster upgrade is planned during a weekend. Walk through the complete procedure to ensure zero production impact: PDB audit, node drain sequence, rollback plan, monitoring.
- Kubernetes uses eventual consistency for its control loops. Describe three specific scenarios where this eventual consistency causes issues, and how each is mitigated.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Summary** — A recap of the chapter's main points. Each bullet below compresses a section.

**Reconciliation-based orchestration system** — A system that keeps starting, stopping, and moving programs until reality matches the declared blueprint *(explained fully in "Difficulty" and "Mental Model" above)*.

**etcd: linearizable KV store (Raft)** — The cluster's single source of truth; "KV" is short for key-value. If it fails, no new writes are possible, running pods keep running, but management stops. Watch its disk space, latency, and whether it has a healthy leader *(explained fully in "1. etcd — The Foundation" above)*.

**API server = HTTP gateway + validation** — It receives requests over HTTP, checks that they are well-formed and allowed, then saves them. A *gateway* is a single entry point.

**Each component stateless and horizontally scalable (except etcd)** — A *stateless* component keeps no private data, so you can run several copies; etcd holds the data and so is special *(explained fully in "Kubernetes API Server Scalability" above)*.

**Scheduling: filter → score → bind** — *(explained fully in "2. The Scheduler — Pod Placement" above)*

**Resources: requests, limits, QoS** — CPU over limit → throttling; memory over limit → OOMKill; evicted last: Guaranteed > Burstable > BestEffort *(explained fully in "3. Resource Requests and Limits" above)*.

**Zero-downtime = `maxUnavailable` + `maxSurge` + `minReadySeconds` + PDB; SIGTERM + `preStop`** — The set of settings that keep a service up during upgrades and shutdowns *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**HPA and stabilization window** — Scales copies by metric relative to requests; the window prevents flapping *(explained fully in "6. Horizontal Pod Autoscaling (HPA)" above)*.

**Security: RBAC, PodSecurity restricted, NetworkPolicy (deny by default)** — Least-privilege identities and strict pod settings *(explained fully in "8. RBAC and Security" above)*, plus a **NetworkPolicy**: a firewall rule saying which pods may talk to which. *Deny by default* means no traffic is allowed unless a rule explicitly permits it — the safest starting point.

**Common failures** — CrashLoopBackOff (read `--previous` logs), OOMKilled (raise the memory limit), Pending (read the events from `describe`), and etcd full (compact and raise the quota) *(explained fully in "Diagnosing a CrashLoopBackOff", "Diagnosing Pending Pods" and "Scenario 2: etcd Disk Full — Complete Cluster Halt" above)*.

</details>

Kubernetes is a reconciliation-based orchestration system that continuously converges actual state to declared desired state:

- **etcd:** Linearizable distributed KV store (Raft). Every Kubernetes object stored here. etcd failure = no new writes, running pods unaffected but cluster management halted. Must be monitored for disk space, latency, and leader health.
- **Control plane:** API server (HTTP gateway + validation), scheduler (pod→node placement via filter+score), controller manager (reconciliation loops per resource type). Each component is stateless and horizontally scalable (except etcd).
- **Scheduling:** Filter (hard constraints: resources, affinity, taints) → Score (soft preferences: locality, spread) → Bind (write nodeName). TopologySpreadConstraints for zone distribution.
- **Resources:** `requests` for scheduling guarantees; `limits` for enforcement. CPU over-limit → throttling. Memory over-limit → OOMKill. QoS: Guaranteed (evicted last) > Burstable > BestEffort (evicted first).
- **Rolling updates:** `maxUnavailable` + `maxSurge` + `minReadySeconds` + PDB = zero-downtime deployments. SIGTERM handling + `preStop: sleep` = clean connection drain.
- **HPA:** scales replicas based on CPU/memory/custom metrics. `averageUtilization` measured against `requests`. Stabilization window prevents flapping.
- **Security:** RBAC (least privilege ServiceAccounts), PodSecurity restricted, NetworkPolicy (deny by default).
- **Common failures:** CrashLoopBackOff (check `--previous` logs), OOMKilled (increase limits), Pending (check describe for scheduling reason), etcd disk full (compact + raise quota).

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Self-check list** — Each ✅ is a skill. If you cannot explain it aloud in your own words, reread the section named.

**Running pod unaffected by API server downtime** — The kubelet on each node remembers what to run and keeps containers going even if the control plane disappears; only changes stop *(explained fully in "Kubernetes Control Plane Architecture" above)*.

**Filter → score → bind** — The three stages of choosing a node for a pod *(explained fully in "2. The Scheduler — Pod Placement" above)*.

**Throttle vs kill** — CPU is a flexible resource: a program can be slowed. Memory is not: when it is over the limit the kernel must kill *(explained fully in "3. Resource Requests and Limits" above)*.

**Rolling update math** — The count of pods created and terminated in order under `maxUnavailable` and `maxSurge` *(explained fully in "Exercise 9 (Rolling Update Sequence)" above)*.

**PDB and hardware failures** — A PDB limits only voluntary disruptions, so a node that dies by itself ignores it *(explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

**Graceful shutdown sequence** — Endpoint removal propagation → `preStop` sleep → SIGTERM → drain in-flight requests → SIGKILL after the grace period *(each step explained fully in "5. Rolling Deployments and Zero-Downtime Strategies" above)*.

</details>

- ✅ Why a running pod is unaffected by API server downtime — kubelet runs locally from last known state
- ✅ The full scheduling pipeline: filter → score → bind
- ✅ Why CPU and memory behave differently at limits: throttle vs kill
- ✅ The rolling update sequence math: pods created and terminated in a specific order
- ✅ Why a PodDisruptionBudget doesn't protect against hardware failures
- ✅ The complete graceful shutdown sequence: endpoint removal propagation → preStop → SIGTERM → drain → SIGKILL

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter 17 — CI/CD and Deployment Pipelines** — The next chapter. A *pipeline* is an automated assembly line that takes new code through a series of steps until it reaches users.

**Kubernetes is how services run in production; Chapter 17 covers how they get there** — This chapter explained where programs run; the next explains the automated route code takes to arrive there *(production explained fully in "Learning Objectives" above)*.

**CI (Continuous Integration)** — Every time a developer saves a code change, an automated system builds the program and runs its tests, catching mistakes within minutes.
- *Analogy:* a quality inspector at the start of an assembly line.

**Building, testing, scanning container images** — *Building* turns code into a runnable package (a container image). *Testing* automatically checks it works. *Scanning* automatically searches the package for known security holes *(container and image explained fully in "Importance" and "Learning Objectives" above)*.

**CD: continuous delivery vs continuous deployment** — *Continuous delivery* means every good change is automatically prepared and pushed to a *staging* environment (a rehearsal copy of production), ready to release with one click. *Continuous deployment* goes further: the release to production is automatic too.

**GitOps with ArgoCD** — The cluster's desired state is stored in Git and a tool keeps the cluster matching it *(explained fully in "Common Senior Engineer Mistakes" above)*.

**Blue-green deployment** — Run two full copies of production side by side: "blue" (live) and "green" (new). Test green, then switch all users to it at once. If something is wrong, switch back immediately.

**Feature flags** — On/off switches in the code that let you release a feature to few users, or turn it off instantly, without redeploying.

**Rollback strategies** — Ways to return quickly to the previous working version when a release goes wrong.

**"Deploys 50 times a day"** — A sign of a mature pipeline: small, frequent, low-risk releases instead of rare, risky ones. *Safely and verifiably* means each release is checked automatically.

</details>

**Chapter 17 — CI/CD and Deployment Pipelines.** Kubernetes is how services run in production. Chapter 17 covers how they get there: continuous integration (building, testing, scanning container images), continuous delivery (pushing to staging), and continuous deployment (automated rollout to production using GitOps with ArgoCD, blue-green deployments, feature flags, and rollback strategies). The chapter where "we push to production manually" becomes "production deploys automatically, safely, and verifiably, 50 times a day."
