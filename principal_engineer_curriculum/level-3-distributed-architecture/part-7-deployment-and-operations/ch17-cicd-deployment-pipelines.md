# Chapter 17 — CI/CD and Deployment Pipelines

## Difficulty

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Chapter** — One self-contained lesson of this curriculum (a curriculum is a planned sequence of lessons). This is Chapter 17. It builds on earlier chapters, but the boxes like this one re-explain every term so you can read it on its own.

**Intermediate** — A difficulty label meaning you should already be comfortable with the basics, and this chapter adds the next layer of detail. It is harder than an introduction, but not the hardest material.

**Advanced** — A difficulty label meaning the ideas go into fine detail that even many working programmers do not fully know. Do not be discouraged: every term is explained from scratch in these boxes.

**→ (arrow)** — A symbol this chapter uses constantly. Depending on context it means "then", "leads to", "becomes" or "goes to". In "Intermediate → Advanced" it means "ranges from Intermediate up to Advanced". In "commit → test → deploy" it means "first this, then that".
- *Example:* "A → B → C" reads as "do A, then B, then C".

</details>

Intermediate → Advanced

## Importance

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Software / program** — Instructions, written by people, that tell a computer what to do. A single piece of software that does one job (a web browser, a banking app, the code behind a shopping website) is called a *program*. Software has no physical form; the machines it runs on are called *hardware*.
- *Analogy:* hardware is a piano; software is the sheet music.

**Code / source code** — The text that programmers write to create software. It looks like very precise, strict English-like instructions. A computer cannot run it directly in that form; it is first turned into something the machine can run (see *build* below).
- *Example:* `print("hello")` is one line of code that tells a program to show the word hello.

**Engineer / developer** — A person who designs, writes and looks after software. "Developer", "programmer" and "software engineer" mean nearly the same thing. A *Principal Engineer* is a very senior one (see below).

**User / customer** — A person who uses a piece of software, for example someone paying through a banking app or watching a video. Engineers care about users because bugs and outages hurt them.

**Server** — A computer whose job is to run programs that other computers (your phone, your laptop) ask for help. When you open a shopping app, it talks to servers that hold the product list and handle your order. Servers usually sit in data centres and run day and night.
- *Analogy:* the kitchen of a restaurant. You (the customer) never see it, but every order is cooked there.

**Production** — The real, live version of a system that real users use, as opposed to practice copies used for testing. "Deploying to production" means making a change visible to real customers. "Bringing down production" means breaking the live service.
- *Analogy:* the live stage performance, as opposed to the rehearsal.
- *Why it matters:* the whole chapter is about changing production safely.

**Deploy / deployment** — To put a new version of software onto the servers so it starts doing real work. A *deployment* is that event. Doing something "50 times per day" simply means that many separate deployments happen every day.
- *Analogy:* a restaurant swapping a dish on the live menu.
- *Example:* a team fixes a typo in the checkout page and deploys it; ten minutes later customers see the fix.

**Version** — One particular snapshot of the software at a point in time. v1 is the older snapshot, v2 the newer one. Teams often keep the old version around so they can go back to it.

**Bug** — A mistake in software that makes it behave wrongly, such as charging a customer twice or crashing. Most engineering effort around testing and deployment exists to catch bugs before real users meet them.

**Feature** — A distinct ability of a product that users can see or use, for example "pay with a saved card" or "dark mode". To *ship* a feature means to make it available to users.

**Sprint** — A short, fixed work period (often two weeks) that many teams use to plan work. "Once per sprint" therefore means roughly once every two weeks.

**Test / automated test** — A small program that checks another program behaves correctly, and reports pass or fail. *Automated* means a machine runs them with no human clicking around. A project can have thousands, and they run in seconds or minutes.
- *Example:* a test that calls `add(2, 3)` and checks the answer is `5`. If someone breaks `add`, the test fails and warns the team.

**Commit** — A saved, named snapshot of a set of code changes, stored in a version-control tool (usually *Git*, explained fully later in this chapter). Each commit records who changed what and when. Engineers make many commits a day.
- *Analogy:* pressing "save" on a document, but with a permanent history of every save and the ability to go back.

**Build** — The step that turns human-written source code into something a computer can actually run (a program file or a package). Compiling, bundling and packaging are all kinds of build.
- *Analogy:* baking: source code is the recipe and ingredients, the build is the oven, and the runnable program is the finished loaf.

**Reproducible** — Giving exactly the same result every time you repeat the process. A *reproducible build* means that building the same code twice produces the same program. This matters because you want to know the thing you tested is the thing you shipped.

**Audit / auditable** — To audit is to look back and check exactly what happened, who did it and when. A process is *auditable* when it leaves a clear written record. Banks and other regulated companies must be able to prove this.
- *Example:* "Who deployed version 17 last Tuesday?" An auditable process can answer in seconds.

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. "Rolled back in under 2 minutes" means the old version was restored within 2 minutes.
- *Analogy:* the Undo button for a release.

**Pipeline** — A fixed, automatic chain of steps that every code change goes through on its way to users, for example check style, run tests, build, deploy. Each step runs only if the one before it succeeded.
- *Analogy:* a factory assembly line with inspection stations along the way. A faulty item is pulled off the line instead of being shipped.

**CI/CD** — Short for *Continuous Integration* and *Continuous Delivery / Deployment*. It means using a pipeline so that every change is automatically tested and prepared for release (and often released) instead of being done by hand. Each piece (CI, delivery, deployment) is explained separately later.
- *Why it matters:* it is the subject of this chapter.

**Incident** — An unplanned problem in a live system that affects users, such as a website being down or payments failing. Teams treat incidents seriously: they investigate, fix and write down what they learned.

**Velocity (deployment velocity)** — How fast a team can safely get changes to users. High velocity means small changes reach users quickly and often.
- *Analogy:* how quickly a delivery company can get parcels from warehouse to door.

**Competitive advantage** — Something that lets a company beat its rivals. Here: a team that can ship improvements and fixes faster than competitors wins customers.

**Reliability** — How consistently a system works as expected, without failing. A reliable service is up when users need it and gives correct answers.

**Principal Engineer** — One of the most senior technical roles at a company. A Principal Engineer is expected to make big design decisions that affect many teams, and to spot risks early. The curriculum is written for people growing toward this role.

</details>

**Must Know** — Deployment velocity is a competitive advantage. Teams that deploy 50 times per day find bugs faster, ship features faster, and recover from incidents faster than teams that deploy once per sprint. But velocity without safety is chaos. CI/CD is the engineering discipline that makes high-frequency deployment safe: every commit is automatically tested, every build is reproducible, every deployment is auditable, and every bad deploy can be rolled back in under 2 minutes. A Principal Engineer who cannot design a safe deployment pipeline is a Principal Engineer who has handed their reliability to chance.

## Prerequisites

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Prerequisite** — Something you should already understand before starting. In this chapter the list names earlier chapters whose ideas this one builds on. If you have not read them, the boxes here still explain every term.

**Service / microservice** — A program that does one clear job (for example "take payments" or "manage orders") and that other programs call over a network. A *microservice* design splits a big application into many small services like this, each owned by a team and deployed on its own.
- *Analogy:* a shopping mall made of separate shops instead of one giant store.

**Traffic** — The flow of requests (messages asking for something) arriving at a service from its users or from other services. "100% of traffic" means every request. "1% of traffic" means one request in a hundred.
- *Analogy:* cars on a road. You can send some cars down a different road.

**Observability** — How well you can understand what a running system is doing by looking at the data it produces (numbers, logs, traces). A system with good observability lets you answer "is it healthy, and if not, why?" without guessing.

**Metric** — A number measured over time that describes how a system is doing, for example requests per second, how many requests failed, or how much memory is used. Charts of metrics are what engineers watch.
- *Example:* "error rate = 0.1%" is a metric saying one request in a thousand failed.

**Tracing (distributed tracing)** — Recording the path a single request takes through many services, with timings for each hop, so you can see where time is spent or where something broke.
- *Analogy:* the tracking page of a parcel, listing every depot it passed through.

**Signal** — Any piece of evidence that tells you the state of a system (a metric, a log line, a trace). The chapter says metrics and traces are "the signals that tell you if a deploy is bad".

**Container** — A package that holds a program together with everything it needs to run (libraries, settings) so it runs the same way on any machine. Containers are lightweight and start in seconds. *Docker* is the best-known tool for making them.
- *Analogy:* a shipping container: whatever is inside, every ship and truck can carry it the same way.

**Cluster** — A group of computers managed together as if they were one big computer. Software called an orchestrator decides which computer runs which program.

**Kubernetes (K8s)** — A very popular open-source system that runs and manages containers across a cluster of computers. It starts them, restarts them if they crash, and spreads them out. "K8s" is a nickname (K, then 8 letters, then s). Most of this chapter assumes your services run on Kubernetes.
- *Analogy:* an airport control tower that decides which plane (container) uses which runway (machine) and handles it if one breaks down.

**Pod** — The smallest unit Kubernetes runs: one container (sometimes a few that work closely together) running on one machine. A service usually has several identical pods so it can handle many users and survive a failure.

**Deployment (Kubernetes object)** — A Kubernetes setting that says "I want N identical pods running this version of my program, and keep it that way". When you change the version in it, Kubernetes swaps old pods for new ones. Do not confuse this with the general word *deployment* (the act of releasing software).

**Rolling update** — A way of releasing a new version by replacing old pods with new ones a few at a time, so the service never fully stops.
- *Example:* with 10 pods, replace 2 at a time: 8 old + 2 new, then 6 old + 4 new, and so on until all 10 are new.

**Service mesh** — An extra layer (often small helper programs next to each pod) that controls and observes how services talk to each other. Among other things it can send exactly 5% of requests to one version and 95% to another. *Istio* is a well-known one.

**Traffic splitting** — Dividing incoming requests between two or more versions of a service by chosen percentages, e.g. 90% to the old version, 10% to the new one.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. If it goes badly, only a few users were affected.
- *Analogy:* miners once carried a canary into a mine: if the bird got sick, everyone knew to leave before it was too dangerous for people.

**Deployment target** — The place a release is sent to run: here, the Kubernetes cluster.

</details>

Chapter 10 — Observability (metrics, tracing — the signals that tell you if a deploy is bad)
Chapter 15 — Service Mesh (canary deployments, traffic splitting)
Chapter 16 — Kubernetes (rolling updates, pods, deployments — the deployment target)

## Learning Objectives

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. Problems are found within minutes of being introduced.
- *Analogy:* tasting the soup after every ingredient instead of only at the end.

**Continuous Delivery (CD)** — Taking CI one step further: every change that passes the tests is automatically packaged and made ready to release, but a human still presses the final "release" button.

**Continuous Deployment (CD)** — Like continuous delivery, but with no human button: every change that passes all checks goes to production automatically. The chapter points out that "CD" is used for both ideas, which is confusing.
- *Example:* delivery = the parcel is packed and waiting by the door; deployment = it is sent without anyone signing off.

**Lint / linter** — A tool that reads source code without running it and flags style problems and likely mistakes (unused variables, suspicious patterns). It is the cheapest and fastest check, so it usually runs first.
- *Analogy:* a spell-checker for code.

**Unit test** — A test of one small piece of code in isolation, such as a single function. It runs in milliseconds and tells you quickly whether that piece works.

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. Slower than unit tests but catches problems that appear only when parts connect.

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses.

**Pipeline** — A fixed, automatic chain of steps that every code change goes through on its way to users, for example check style, run tests, build, deploy. *(explained fully in "Importance" above)*

**Build** — The step that turns human-written source code into something a computer can actually run (a program file or a package). *(explained fully in "Importance" above)*

**Container image** — A read-only package (a template) from which containers are started. You *build* an image once, store it, and start as many containers from it as you like. The image holds the program and everything it needs.
- *Analogy:* an image is a cookie cutter; each running container is one cookie.

**Registry (container registry)** — An online storage service for container images, like a library for them. You *push* (upload) an image after building it, and servers *pull* (download) it to run it. Examples: Docker Hub, GitHub Container Registry (`ghcr.io`).

**Publish / push** — To upload something to a shared location. "Build and publish" means: build the image, then upload it to the registry so servers can fetch it.

**Git** — The most popular tool for tracking changes to code. It stores every version (every commit) so people can work in parallel, compare versions and go back in time. A folder tracked by Git is called a *repository* (repo). Services such as GitHub and GitLab host repos online.

**Source of truth** — The one place that is treated as definitely correct. If two places disagree, the source of truth wins.
- *Example:* if a spreadsheet and a calendar disagree about a meeting time, you decide which one is the master.

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. To change production you change Git. Explained in detail in section 2 below.

**ArgoCD** — A tool that runs inside Kubernetes, watches a Git repository, and makes the cluster match what Git describes. It is the most common GitOps tool, and the main one used in this chapter.

**Blue-green deployment** — Running two full copies of production: "blue" (current) and "green" (new). When green is ready, you switch all users to green at once. Explained in detail in the section on deployment strategies.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Feature flag** — An on/off switch inside the code that decides whether a feature is active. Code for the feature can be deployed switched off, then turned on later without deploying again. Explained in detail later.

**Trade-off** — A situation where improving one thing costs you another. Blue-green gives instant rollback but costs double the machines. Engineers rarely find a perfect option; they choose the best balance.
- *Analogy:* a faster car uses more fuel.

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**Automated rollback** — A rollback that software performs by itself the moment it detects bad numbers, with no human needed.

**Metric** — A number measured over time that describes how a system is doing, for example requests per second, how many requests failed, or how much memory is used. *(explained fully in "Prerequisites" above)*

**Progressive delivery** — Releasing a change gradually (1%, then 10%, then 50%...) while automatically checking health at every step, instead of switching everything at once. Canary releases are one form.

**Deploy gate / quality gate** — A checkpoint in a pipeline that must pass before the release continues. It can be a human approval or an automatic check, such as "error rate below 1%". If it fails, the release stops.
- *Analogy:* a security gate at an airport.

**Supply chain security** — Protecting every step between writing code and running it (the libraries you download, the build machines, the stored images) from tampering. Like food safety: the meal is only safe if every supplier is trustworthy.

**Digital signature / signed image** — A piece of data, created with a secret key, that proves who made something and that it has not been changed since. A *signed container image* carries such a proof, so servers can refuse images that are unsigned or altered.
- *Analogy:* a tamper-proof seal with the manufacturer's stamp.

**SBOM (Software Bill of Materials)** — A complete ingredient list of a program: every library and component inside it, with versions. If someone announces that a particular library is dangerous, you can check the list instead of guessing.

**SLSA provenance** — *Provenance* is a record of where something came from and how it was made (which code, which build machine). *SLSA* (pronounced "salsa", Supply-chain Levels for Software Artifacts) is a published set of levels for how trustworthy that record and the build process are.

**Kubernetes (K8s)** — A very popular open-source system that runs and manages containers across a cluster of computers. *(explained fully in "Prerequisites" above)*

**Platform / Kubernetes-native** — A *platform* is the shared foundation that many services run on. *Kubernetes-native* means designed around Kubernetes from the start, using its own building blocks instead of fighting them.

**Twelve-Factor App** — A list of twelve design rules (written by Heroku, a hosting company, in 2012) for building programs that are easy to deploy and run anywhere. It is covered in section 8 below.

**Portability** — How easily something can be moved between environments (your laptop, a test setup, a cloud provider) and still work.

</details>

By the end of this chapter you will be able to:

1. Distinguish CI (continuous integration), CD (continuous delivery), and CD (continuous deployment) — and explain when each is appropriate.
2. Design a multi-stage CI pipeline: lint, unit test, integration test, security scan, build, and publish.
3. Explain the GitOps model — how Git becomes the source of truth for production state, and how ArgoCD implements it.
4. Design blue-green deployments, canary releases, and feature flags — explaining the trade-offs of each.
5. Implement deployment safety mechanisms: automated rollback, progressive delivery, deploy-gate metrics.
6. Describe supply chain security: signed container images, SBOM (Software Bill of Materials), SLSA provenance.
7. Design a deployment pipeline for a Kubernetes-native platform: image build → scan → push → GitOps apply → progressive rollout → automatic rollback.
8. Explain the Twelve-Factor App principles as they apply to deployment portability.

## Why This Matters

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Transaction (financial)** — One money operation, such as a card payment or a bank transfer. A "transaction processing service" is the program that handles these. It must be correct and always available, because mistakes cost real money.

**Database** — A program that stores information in an organised way so it can be saved, searched and updated reliably, such as a table of customers and orders. Almost every service keeps its important data in one.
- *Analogy:* a giant, very fast filing cabinet with a clerk who never loses a file.

**Configuration (config) / misconfiguration** — *Configuration* is the set of settings a program reads when it starts, such as which database to connect to, how many workers to use, or which feature to enable. It is separate from the code. A *misconfiguration* is a wrong setting.
- *Example:* the program works perfectly but is told to connect to a database address that does not exist, so every payment fails.

**Connection string** — A short piece of text that tells a program how to reach a database or other service: the address, port, user name and often the password.
- *Example:* `postgresql://user:pass@db.internal:5432/payments` means "database type PostgreSQL, log in as user with password pass, on machine db.internal, port 5432, database called payments".

**SSH** — A secure way to log into another computer over the network and type commands on it as if you were sitting there. "Engineers SSHed into servers" means each engineer logged into each server by hand and ran commands.

**Script / deployment script** — A file of commands that runs automatically from top to bottom, saving people from typing them. A *deployment script* is one that copies new code to servers and restarts it. The problem described: it did not check that the settings were valid.

**Validate** — To check that something is correct before using it. "Didn't validate configuration" means the script never checked whether the settings made sense.

**Manual vs automated** — *Manual* means done by a person step by step. *Automated* means done by a machine following written rules. Manual steps are slower and people make mistakes, especially when tired.

**Incident** — An unplanned problem in a live system that affects users, such as a website being down or payments failing. *(explained fully in "Importance" above)*

**Degradation (partial service degradation)** — When a service still works but worse than normal: slow, or failing for some users or some operations but not all.

**Diagnose** — To work out why something is broken by investigating clues (error messages, charts, recent changes), like a doctor does.

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**Production-like** — Set up to resemble the live system closely (same kind of settings, similar data and software). Tests are only trustworthy if they run in conditions close to the real thing.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Traffic** — The flow of requests (messages asking for something) arriving at a service from its users or from other services. *(explained fully in "Prerequisites" above)*

**Metric** — A number measured over time that describes how a system is doing, for example requests per second, how many requests failed, or how much memory is used. *(explained fully in "Prerequisites" above)*

**Database connection error** — A failure message saying the program could not reach or log into its database. It is a classic symptom of a wrong connection string and a strong signal for an automatic rollback.

**On-call** — A rota in which an engineer must be reachable (often by phone alarm, even at 2 AM) to respond if the live system breaks. "No engineer needed at 2 AM" means the system fixed itself without waking anyone.

**Failure mode** — A particular way a system can go wrong. Designing for failure modes means asking in advance "what could break here, and what will happen when it does?".

**Near-miss** — A problem that was caught before it hurt anyone. Safety fields call this a close call; the story contrasts a 4-hour incident with a near-miss that never reached users.

**Pipeline** — A fixed, automatic chain of steps that every code change goes through on its way to users, for example check style, run tests, build, deploy. *(explained fully in "Importance" above)*

</details>

In 2020, a major financial platform deployed a new version of their transaction processing service. The deployment was manual: engineers SSHed into servers and ran deployment scripts. The new version had a misconfiguration — a wrong database connection string. The deployment script didn't validate configuration. The result: 4 hours of partial service degradation while engineers diagnosed the issue and manually rolled back.

With a well-designed CI/CD pipeline:
- The misconfiguration would be caught by integration tests (test with production-like config)
- The deployment would be a canary: 1% of traffic → verify metrics → 100%
- On the first sign of DB connection errors: automatic rollback in 90 seconds
- The entire diagnosis and rollback: automated, no engineer needed at 2 AM

The difference between the incident and the near-miss: a deployment pipeline designed by someone who thought about failure modes.

---

## Mental Model

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Mental model** — A simple picture in your head that helps you reason about something complicated. This section gives one sentence to remember the whole chapter by.

**Pipeline** — A fixed, automatic chain of steps that every code change goes through on its way to users, for example check style, run tests, build, deploy. *(explained fully in "Importance" above)*

**Artifact** — A file or package produced by a build that gets stored and later deployed, for example a container image. The pipeline's job is to decide whether one specific artifact is safe to release further.
- *Analogy:* a finished product coming off the factory line.

**Stage** — One step (or group of steps) of a pipeline, such as "lint" or "integration test". Stages run in order, and each one adds more confidence.

**Lint / linter** — A tool that reads source code without running it and flags style problems and likely mistakes (unused variables, suspicious patterns). *(explained fully in "Learning Objectives" above)*

**Syntactically vs logically correct** — *Syntax* is the grammar of a programming language; code is syntactically correct if it follows those rules (a linter checks this). *Logic* is whether the code does the right thing (tests check this).
- *Example:* "Cat the on sat mat" is grammatically wrong; "The mat sat on the cat" is grammatical but means something silly.

**Unit test** — A test of one small piece of code in isolation, such as a single function. *(explained fully in "Learning Objectives" above)*

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**Dependency** — Something a program needs in order to work. It can be a *library* (reusable code written by others that you include) or another service or database it talks to. "Behaves correctly with its dependencies" means it works when connected to those other parts.

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses. *(explained fully in "Learning Objectives" above)*

**Vulnerability / CVE** — A weakness in software that an attacker could exploit. Publicly known ones are given an ID called a *CVE* (Common Vulnerabilities and Exposures), such as CVE-2021-44228. "No known vulnerabilities" means none are on those public lists for the parts you use.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Real traffic / under real traffic** — Requests from actual users, as opposed to test requests invented by engineers. Real traffic is messier and more varied, so it reveals problems that tests miss.

**Scale / at scale** — The size of the load a system carries (number of users, requests per second). "Trust this version at scale" means being confident it will behave well when all users are on it.

**Rollout / full rollout** — The process of releasing a version to users. A *full rollout* means it now serves 100% of them.

**Exposure / unproven change** — *Exposing* users to a change means letting them use it. An *unproven* change is one without enough evidence yet that it is safe. The pipeline widens exposure only as evidence grows.

</details>

> **A CI/CD pipeline is a trust machine. Each stage adds evidence that the artifact is safe to deploy further. Lint + unit tests: "the code is syntactically and logically correct." Integration tests: "the service behaves correctly with its dependencies." Security scan: "no known vulnerabilities in this build." Canary deploy: "the service behaves correctly under real traffic." Full rollout: "we have enough evidence to trust this version at scale." The pipeline is not just about automation — it is about systematically building confidence before exposing more users to an unproven change.**

---

## Intuition

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Analogy** — A comparison with something familiar so a new idea becomes easier to grasp. This section compares deployment to certifying aircraft parts.

**Artisanal (hand-made) deployment** — Releasing software by hand, case by case, like a craftsman making one-off items: no standard process, no automatic checks. It works until it doesn't.

**Unit test** — A test of one small piece of code in isolation, such as a single function. *(explained fully in "Learning Objectives" above)*

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**Staging environment** — A practice copy of production where a new version is tried out with test data before real users get it. Also called a *pre-production* environment.
- *Analogy:* the dress rehearsal before opening night.

**Monitoring** — Continuously watching metrics and alerts to notice problems quickly. "Instruments monitored" in the analogy is the airplane equivalent.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Fleet** — In the analogy, all the aircraft. In software, it means all your servers or instances. "1% of the fleet" is a canary.

**Rollout / full rollout** — The process of releasing a version to users. *(explained fully in "Mental Model" above)*

**Deploy gate / quality gate** — A checkpoint in a pipeline that must pass before the release continues. *(explained fully in "Learning Objectives" above)*

**Revert / reverts** — To undo a change and return to the earlier state. "The fleet reverts to the previous certified version" means going back to the last version that passed all the checks.

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

</details>

Think of CI/CD like an aircraft certification process.

**Without CI/CD (artisanal deployment):** An engineer builds a new plane part in the shop, bolts it directly onto the plane in service, hopes it works. If it breaks mid-flight, the pilots scramble to recover.

**With CI/CD:**
1. **Unit test:** Part tested in isolation on the bench (does it have the right dimensions?).
2. **Integration test:** Part tested with the components it connects to (does it fit? does it interact correctly?).
3. **Staging flight test:** Part installed on a test aircraft. One test flight. Instruments monitored.
4. **Canary production:** Part installed on 1% of the fleet. Real flights, real monitoring.
5. **Full rollout:** Evidence gathered. Rollout to 100%.

Each stage gates the next. Evidence accumulates. The engineer doesn't guess at safety — the process proves it. And if anything fails: the part is pulled. The fleet reverts to the previous certified version.

---

## Visual Explanation

### The Complete Pipeline

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Box-and-arrow diagram** — The picture below is drawn with text characters: boxes made of ┌ ─ ┐ │ └ ┘, and arrows made of → ▼ ← (arrowheads show direction of flow). Read it top to bottom and left to right.
- *Tip:* `→` between two boxes means "when this finishes successfully, the next one starts".

**GitHub / GitLab** — Websites that host Git repositories and add collaboration tools (reviews, issue lists, automatic pipelines). "Developer pushes code → GitHub" means the engineer uploads their commits to one of these.

**Push (git push)** — Uploading your local commits to the shared copy of the repository on GitHub/GitLab so others (and the automatic pipeline) can see them.

**GitHub Actions** — GitHub's built-in automation service. You describe a pipeline in a text file in your repository, and GitHub starts temporary machines to run it every time something happens (a push, a pull request).

**Jenkins** — An older, very widely used open-source automation server that you install and run yourself to build, test and deploy software. Competes with GitHub Actions and GitLab CI.

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**Lint / linter** — A tool that reads source code without running it and flags style problems and likely mistakes (unused variables, suspicious patterns). *(explained fully in "Learning Objectives" above)*

**Unit test** — A test of one small piece of code in isolation, such as a single function. *(explained fully in "Learning Objectives" above)*

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**docker-compose** — A tool that starts several containers together from one settings file, so you can run your program plus a database plus a cache on one machine for testing. *Note:* the newer spelling is `docker compose` (with a space); the hyphenated command is the older version.

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses. *(explained fully in "Learning Objectives" above)*

**Trivy** — A free tool (by Aqua Security) that scans code folders, libraries and container images for known vulnerabilities. Prints a report and can fail the pipeline if serious problems are found.

**Snyk** — A commercial security company whose tool does a similar job to Trivy: it checks the libraries you use against lists of known vulnerabilities.

**Container image** — A read-only package (a template) from which containers are started. *(explained fully in "Learning Objectives" above)*

**Registry (container registry)** — An online storage service for container images, like a library for them. *(explained fully in "Learning Objectives" above)*

**Docker buildx** — An extension of Docker's build command that can build images for several types of CPU in one go and has better caching.

**Multi-arch (multi-architecture)** — An image built for more than one *CPU architecture*, meaning more than one family of processor design. The two common ones are `amd64` (also called x86-64, used in most PCs and servers) and `arm64` (used in phones, Apple Silicon laptops and many cheaper cloud servers). A multi-arch image runs on both.

**Tag (image tag)** — A short label attached to a version of an image so you can refer to it, like `payment:1.4` or `payment:sha-a1b2c3d`. The part after the colon is the tag.

**SHA / commit hash / git SHA** — A long, unique code made from a commit's contents, such as `a1b2c3d4e5...`. Developers shorten it to the first 7-8 characters (`a1b2c3d`). Two different commits never share one in practice, so it works as a precise ID for "exactly this version of the code". *SHA* stands for Secure Hash Algorithm.
- *Example:* tagging an image `sha-a1b2c3d` tells you exactly which commit it was built from.

**Pull request (PR) / merge** — A request on GitHub/GitLab asking teammates to review your changes and *merge* them (combine them) into the main code. The pipeline runs on the PR first. "Block PR merge" means the Merge button is disabled until the checks pass.

**Fail fast / "FAIL: stop pipeline"** — Stopping as soon as a problem is found instead of carrying on. It saves time and prevents a broken version from moving forward.

**CD pipeline** — The second half of the whole process: it takes the finished, tested image and gets it running in each environment (dev, staging, production).

**ArgoCD** — A tool that runs inside Kubernetes, watches a Git repository, and makes the cluster match what Git describes. *(explained fully in "Learning Objectives" above)*

**Flux / Spinnaker** — Other deployment tools in the same category as ArgoCD. *Flux* is another GitOps tool for Kubernetes. *Spinnaker* (from Netflix) is a larger deployment tool that coordinates releases across many environments and cloud providers.

**Manifest** — A file that describes what should run on Kubernetes (which image, how many copies, what settings). "k8s-manifests" is the name of the repository that stores those files.

**YAML** — A plain-text format for writing settings, using indentation to show structure. Files end in `.yaml` or `.yml`. Kubernetes manifests and GitHub Actions workflows are written in it.
- *Example:* the two lines `name: payment` and `replicas: 3` define two settings, a name and a number of copies.

**Environment (dev / staging / production)** — A separate, complete copy of the system for a particular purpose. *Dev* (development) is for engineers' experiments, *staging* is the near-identical rehearsal copy, *production* is the live one. A change is *promoted* from dev to staging to production as confidence grows.

**Manual gate vs auto** — A *manual gate* is a step where a human must click Approve. *Auto* means the step happens on its own. The diagram says production can use either.

**Progressive delivery** — Releasing a change gradually (1%, then 10%, then 50%...) while automatically checking health at every step, instead of switching everything at once. *(explained fully in "Learning Objectives" above)*

**Flagger** — A tool that automates canary releases on Kubernetes. It moves traffic in steps (1%, 10%, 25%...), reads the metrics, and rolls back automatically if they look bad.

**Error rate** — The share of requests that fail, as a percentage. "Error rate > 1%" means more than 1 request in 100 failed, which triggers the rollback.

**~ (tilde) and ranges like 1% → 10%** — A `~` before a number means "approximately", so `~3m` is about 3 minutes (`m` = minutes, `s` = seconds). A chain like `1% → 10% → 25%` shows the share of users on the new version increasing step by step.

</details>

```
Developer pushes code → GitHub/GitLab
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CI Pipeline (GitHub Actions / Jenkins)        │
│                                                                 │
│  ┌──────┐  ┌──────────┐  ┌───────────────┐  ┌──────────────┐  │
│  │ Lint │→ │Unit Test │→ │ Integration   │→ │ Security     │  │
│  │      │  │ (fast,   │  │ Test (docker- │  │ Scan         │  │
│  │      │  │  ~1 min) │  │  compose,~5m) │  │ (Trivy,      │  │
│  └──────┘  └──────────┘  └───────────────┘  │  Snyk, ~2m)  │  │
│                                              └──────┬───────┘  │
│                                                     │          │
│  ┌────────────────────┐  ┌───────────────────────┐  │          │
│  │ Build & Push Image │← │ FAIL: stop pipeline   │  │          │
│  │ (Docker buildx,    │  │ block PR merge        │  │          │
│  │  multi-arch, ~3m)  │  └───────────────────────┘  │          │
│  └─────────┬──────────┘                             │          │
│            │ image: registry/payment:sha-a1b2c3d    │          │
└────────────┼────────────────────────────────────────┘          │
             │                                                    │
             ▼                                                    │
┌────────────────────────────────────────────────────────────────┐
│              CD Pipeline (ArgoCD / Flux / Spinnaker)           │
│                                                                │
│  Git repo: k8s-manifests/payment/deployment.yaml              │
│  (PR auto-opened: update image tag to sha-a1b2c3d)            │
│                                                                │
│  ┌───────────────┐   ┌──────────────┐   ┌────────────────┐    │
│  │  Deploy to    │→  │ Deploy to    │→  │ Deploy to      │    │
│  │  dev          │   │  staging     │   │  production    │    │
│  │  (auto)       │   │  (auto)      │   │  (manual gate  │    │
│  │               │   │              │   │   or auto)     │    │
│  └───────────────┘   └──────────────┘   └───────┬────────┘    │
│                                                  │             │
│                                      ┌───────────┴──────────┐  │
│                                      │  Progressive Delivery │  │
│                                      │  (Flagger)           │  │
│                                      │  1% → 10% → 25%      │  │
│                                      │  → 50% → 100%        │  │
│                                      │  Auto-rollback on    │  │
│                                      │  error rate > 1%     │  │
│                                      └──────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

### GitOps Flow

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Branch (feature branch / main)** — A separate line of development in Git. *main* is the primary branch that always holds the official code; a *feature branch* is a temporary copy where someone develops one change, later merged back into main.
- *Analogy:* drafting changes on a photocopy of a document before updating the master.

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**Pull request (PR) / merge** — A request on GitHub/GitLab asking teammates to review your changes and *merge* them (combine them) into the main code. *(explained fully in "The Complete Pipeline" above)*

**SHA / commit hash / git SHA** — A long, unique code made from a commit's contents, such as `a1b2c3d4e5...`. *(explained fully in "The Complete Pipeline" above)*

**Tag (image tag)** — A short label attached to a version of an image so you can refer to it, like `payment:1.4` or `payment:sha-a1b2c3d`. *(explained fully in "The Complete Pipeline" above)*

**Desired state vs actual state** — *Desired state* is what you have declared you want (e.g. "3 copies of version sha-a1b2c3d"). *Actual state* is what really runs right now. A GitOps tool keeps comparing the two and fixes any difference.
- *Analogy:* a thermostat: you set 21 degrees (desired), it reads the room (actual), and acts when they differ.

**ArgoCD** — A tool that runs inside Kubernetes, watches a Git repository, and makes the cluster match what Git describes. *(explained fully in "Learning Objectives" above)*

**Poll vs webhook** — Two ways to learn about a change. *Polling* means asking repeatedly on a timer ("anything new?" every 3 minutes). A *webhook* means the other system sends you a message the moment something happens, so it is faster.

**kubectl** — The command-line tool used to talk to a Kubernetes cluster ("kube control"). `kubectl apply` sends a manifest to the cluster so it makes it real; `kubectl diff` shows what would change.

**Sync / sync status** — ArgoCD's act of making the cluster match Git. Statuses: *Synced* (they match), *OutOfSync* (they differ), *Error* (it tried and failed).

**Field path (spec.template.spec.containers[0].image)** — A dotted address that points to one value inside a YAML file. Each word is a nested level, and `[0]` means "the first item in the list" (computers count from zero). This path means "the image of the first container in the pod template".

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**Audit / auditable** — To audit is to look back and check exactly what happened, who did it and when. *(explained fully in "Importance" above)*

**git log / git revert / audit trail** — `git log` lists the history of commits (who, when, why). `git revert` creates a new commit that undoes an earlier one, so history is kept. Because every deployment is a commit, the log is your *audit trail*: a trustworthy record of what changed.

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

</details>

```
Developer flow:
  1. Push code → feature branch → CI runs → PR opened
  2. PR merged to main → CI runs → image built, tagged with git SHA
  3. Automated commit to k8s-manifests repo: payment/deployment.yaml
     spec.template.spec.containers[0].image: payment-service:sha-a1b2c3d

ArgoCD flow:
  1. ArgoCD watches k8s-manifests repo (polls every 3 minutes or webhook)
  2. Detects: desired state (git) ≠ actual state (cluster)
  3. Syncs: applies kubectl diff → applies changes
  4. Reports: sync status (Synced/OutOfSync/Error)

Result: git commit IS the deployment event.
  - Every change to production is a git commit (auditable, reversible)
  - No direct kubectl apply to production
  - Rolling back: revert the git commit → ArgoCD re-syncs old state
  - Who deployed what when: git log
```

---

## Core Concepts

### 1. Continuous Integration — Build Fast, Fail Fast

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**Integration failure / merge conflict** — A problem that appears only when two people's changes are combined, even though each worked fine alone. The longer people work separately, the bigger and more painful these collisions become, which is why CI says to merge often.

**Branch (feature branch / main)** — A separate line of development in Git. *(explained fully in "GitOps Flow" above)*

**Context-switch / flow** — *Flow* is the focused state in which a person is productive. If a check takes 45 minutes, an engineer starts something else; when the result arrives they must reload the earlier task in their head. That mental cost is a *context switch*.

**Flaky test** — A test that sometimes passes and sometimes fails on the very same code, usually because of timing or shared resources. Teams learn to ignore failures, so real bugs slip through.
- *Analogy:* a smoke alarm that goes off every time you cook toast: soon nobody reacts.

**Deterministic / isolation / shared state** — *Deterministic* means the same input always gives the same result. *Isolation* means each pipeline run happens in a clean, separate environment and cannot be affected by earlier runs. *Shared state* means leftover data that different runs could both touch; it should be avoided.

**Pipeline** — A fixed, automatic chain of steps that every code change goes through on its way to users, for example check style, run tests, build, deploy. *(explained fully in "Importance" above)*

**Stage** — One step (or group of steps) of a pipeline, such as "lint" or "integration test". *(explained fully in "Mental Model" above)*

**GitHub Actions workflow file** — The YAML file (in `.github/workflows/`) that describes a pipeline. Its main parts: `name` (a label), `on` (what triggers it), and `jobs` (the work).
- *Example:* `on: push: branches: [main, 'feature/**']` means "run whenever someone pushes to `main` or to any branch whose name starts with `feature/`". `**` is a wildcard meaning "anything here, including slashes". `pull_request` triggers when a pull request is opened or updated.

**Job / steps / runs-on / needs** — A *job* is a group of steps that runs together on one machine. `runs-on: ubuntu-latest` picks that machine type (a fresh Linux computer, Ubuntu being a popular Linux version, called a *runner*). `steps:` is the ordered list of actions. `needs: lint` means "wait until the `lint` job succeeded"; jobs without `needs` between them run at the same time (in parallel).

**Linux / Ubuntu / Alpine** — *Linux* is a free operating system (the base software that manages a computer) that powers most servers. *Ubuntu* and *Alpine* are two "flavours" (distributions) of it: Ubuntu is full-featured and large, Alpine is tiny (about 5 MB) and popular for containers.

**uses / with / name / run** — Keywords inside a step. `name:` is a human-readable label. `uses:` runs a ready-made action written by someone else (like `actions/checkout@v4`, which downloads your repository onto the runner; `@v4` is its version). `with:` passes settings to that action. `run:` types shell commands. A `|` after `run:` means "the following indented lines are a multi-line script"; `>-` means "join the following lines into one line".

**env / environment variable** — An *environment variable* is a named setting given to a running program from outside, like `DB_URL=...`. In the workflow, `env:` sets them. Programs read them at start-up, so the same code can behave differently in different places without being changed.

**Lint / linter** — A tool that reads source code without running it and flags style problems and likely mistakes (unused variables, suspicious patterns). *(explained fully in "Learning Objectives" above)*

**golangci-lint, eslint, flake8, checkstyle** — Linters for different programming languages: `golangci-lint` for Go, `eslint` for JavaScript/Node.js, `flake8` for Python, Checkstyle (run through `./mvnw`, the Maven wrapper script) for Java. `./...` is Go's shorthand for "this folder and all folders under it". Lines starting with `#` (and `# or:`) are comments: notes for humans that the computer ignores.

**Go, Node.js, Python, Java** — Four popular programming languages. *Go* (from Google) is fast and common for cloud services and is the language used in this chapter's examples. *Node.js* runs JavaScript on servers. *Python* is known for readability. *Java* is a long-established language used in big companies.

**Unit test** — A test of one small piece of code in isolation, such as a single function. *(explained fully in "Learning Objectives" above)*

**go test and its flags** — `go test ./...` runs all the tests in a Go project. `-race` turns on the *race detector*, which looks for *data races* (two parts of a program changing the same data at the same time without coordination, a classic cause of random bugs). `-coverprofile=coverage.out` records which lines of code the tests touched into a file. `-covermode=atomic` makes that counting safe when tests run in parallel. `-timeout 10m` stops tests that take longer than 10 minutes, and `-v` prints details (verbose).

**Code coverage / coverage gate** — The percentage of your code lines that are executed by at least one test. 80% coverage means 20% of lines are never tested. A *coverage gate* fails the pipeline if coverage is below a target (here 80%). *Caution:* high coverage does not prove good tests, but low coverage proves missing ones.

**Shell tools: pipe, $(), grep, awk, sed, bc, tail** — These small commands are combined in the coverage script. The `|` (pipe) sends the output of one command into the next. `$(...)` runs the command inside and substitutes its output. `tail -1` keeps the last line. `grep total` keeps lines containing "total". `awk '{print $3}'` prints the third word of each line. `sed 's/%//'` deletes the `%` sign. `bc -l` is a calculator for decimals (the shell cannot compare decimals itself). `echo` prints text. `tr -d '%'` also deletes characters.
- *Example:* a line `total: (statements) 83.2%` becomes `83.2` after `awk` and `sed`, and then the script checks whether it is below 80.

**Exit code (exit 1)** — Every command ends with a number. `0` means success; any other number (like `1`) means failure. A pipeline sees a non-zero exit code and marks the step as failed, which is how scripts can "fail the build". `if (( ... )); then ... fi` is the shell's "if this is true, do that" structure.

**Codecov** — A hosted service that stores and charts test-coverage reports so you can watch coverage over time. The `codecov-action` uploads `coverage.out` to it.

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**services (sidecar containers for a job)** — A GitHub Actions feature that starts helper containers (a database, a cache) next to your test job so integration tests have real dependencies to talk to. They are thrown away after the job.

**PostgreSQL (postgres) / Redis** — *PostgreSQL* is a popular open-source database that stores data in tables and answers questions written in a language called SQL. *Redis* is a very fast in-memory data store, often used as a cache (a quick-access copy of data that is slow to fetch). In the YAML, `image: postgres:15` means "start the container image named postgres, version tag 15", and `redis:7-alpine` means Redis 7 on the small Alpine Linux.

**Health check options** — A health check is a command the system runs regularly to see whether a container is ready. `--health-cmd pg_isready` uses the Postgres tool that answers "are you ready for connections?"; `redis-cli ping` expects the reply `PONG`. `--health-interval 10s` means every 10 seconds, `--health-timeout 5s` gives up on a single check after 5 seconds, and `--health-retries 5` allows 5 failures before declaring it unhealthy. The tests start only when the helper is ready.

**URL, localhost, port** — A *URL* is a structured address such as `postgresql://postgres:test@localhost:5432/testdb` (type://user:password@machine:port/name). *localhost* means "this same computer". A *port* is a numbered door on a computer; each program listens on its own (Postgres uses 5432, Redis 6379).

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses. *(explained fully in "Learning Objectives" above)*

**trivy fs, snyk test, npm audit, --severity, --exit-code** — Commands that check for vulnerabilities. `trivy fs .` scans the current folder ("fs" = file system); `--severity HIGH,CRITICAL` only cares about the most serious findings; `--exit-code 1` makes the command return failure if it finds any, so the pipeline stops. `snyk test` and `npm audit` (the Node.js package manager's check) do the same job with different tools.

**SAST (and semgrep, gosec, bandit)** — *Static Application Security Testing*: reading the source code, without running it, to find insecure patterns (for example building a database query by pasting user text into it). `semgrep` works for many languages, `gosec` for Go, `bandit` for Python. "Static" means "without running"; the opposite (testing the running program) is *dynamic* testing.

**OIDC / permissions** — *OpenID Connect* is a standard way for one system to prove who it is to another without a stored password: GitHub vouches for the job with a short-lived signed token. The `permissions:` block lists what the job may do (`contents: read` read the repo, `packages: write` upload images, `id-token: write` ask for that identity token). Giving a job the minimum permissions is the *principle of least privilege*.

**Registry (container registry)** — An online storage service for container images, like a library for them. *(explained fully in "Learning Objectives" above)*

**docker/build-push-action and its options** — A ready-made action that builds an image and pushes it. `context: .` means "use this folder as the build material"; `push: true` uploads the result; `tags:` lists the labels to apply; `platforms:` lists the CPU types to build for (`linux/amd64,linux/arm64`); `cache-from`/`cache-to: type=gha` reuse and store a build cache inside GitHub so the next build is faster (`mode=max` caches all layers).

**${{ github.sha }} / expressions** — In workflow files, `${{ ... }}` is a placeholder that GitHub fills in while running. `github.sha` is the commit's SHA, `secrets.NAME` a stored secret. `ghcr.io/company/payment-service` is an image address at GitHub's registry.

**latest tag** — A conventional tag that points to "the newest" image. It is *mutable*: its meaning changes whenever someone pushes. *Note:* this chapter tags with `latest` here yet later warns not to deploy by `latest`; it is acceptable as a convenience label, but deployments should reference the SHA tag.

**Multi-arch (multi-architecture)** — An image built for more than one *CPU architecture*, meaning more than one family of processor design. *(explained fully in "The Complete Pipeline" above)*

**\ (backslash line continuation)** — A backslash at the end of a shell line means "the command continues on the next line", used to keep long commands readable.

**Container image** — A read-only package (a template) from which containers are started. *(explained fully in "Learning Objectives" above)*

**cosign / Sigstore / Rekor / keyless signing** — *cosign* is a tool that digitally signs container images. *Sigstore* is the project behind it. *Rekor* is a public, append-only *transparency log* (a notebook where entries can be added but never erased), so anyone can check that a signature really exists. *Keyless* signing proves identity using the build job's OIDC token instead of a private key you must guard. *Note:* the `COSIGN_EXPERIMENTAL=1` setting is from older versions; in cosign 2.x keyless signing is the default and it is no longer needed.

**SBOM (Software Bill of Materials)** — A complete ingredient list of a program: every library and component inside it, with versions. *(explained fully in "Learning Objectives" above)*

**syft / spdx-json / redirect** — *syft* inspects an image and lists everything inside it. `-o spdx-json` picks the output format (SPDX is a standard SBOM format, written as JSON, a text data format). `> sbom.json` saves the output to a file instead of printing it. Uses: compliance, tracking vulnerabilities and *license auditing* (checking each library's legal terms allow your use).

**Dockerfile** — A text recipe that tells Docker how to build an image, one instruction per line (each instruction usually creates one *layer*). Key instructions: `FROM` (start from a base image), `WORKDIR` (set the working folder), `COPY` (copy files in), `RUN` (run a command while building), `USER` (which user the program runs as), `EXPOSE` (documents the port), `ENTRYPOINT` (the command to run when the container starts).

**Multi-stage build / AS builder / COPY --from** — Using more than one `FROM` in a Dockerfile: the first stage (named with `AS builder`) has all the compilers and tools needed to build the program; the second stage starts clean and copies *only* the finished program from it with `COPY --from=builder`. The final image then contains no build tools.
- *Analogy:* a kitchen builds the meal, but only the plated meal is sent to the table, not the pots and pans.

**Layer / layer cache** — Each Dockerfile instruction produces a *layer*. If an instruction and everything before it are unchanged, Docker reuses the stored layer instead of redoing the work. So order instructions from least-changing to most-changing. Copying `go.mod` and downloading libraries first means a code edit does not trigger a re-download.

**go.mod / go.sum / go mod download** — `go.mod` lists the libraries a Go program needs; `go.sum` stores their checksums (fingerprints to detect tampering). `go mod download` fetches them.

**go build, CGO_ENABLED=0, -ldflags="-s -w"** — `go build -o payment-service ./cmd/server` compiles the code in `./cmd/server` into a program file named `payment-service`. `CGO_ENABLED=0` (set before the command) tells Go not to link to C libraries, so the output is *static* (self-contained) and can run in an image with nothing else. `-ldflags="-s -w"` removes *debug symbols* (extra info that helps debugging but makes the file bigger).

**distroless / nonroot / attack surface** — *Distroless* images (from Google, at `gcr.io/distroless/...`) contain only your program and the bare minimum, with no shell and no package manager. The less software present, the smaller the *attack surface* (the set of things an attacker could abuse) and the fewer CVEs. `nonroot` means the program runs as an ordinary user, not the all-powerful `root` user. `USER nonroot:nonroot` selects it, `EXPOSE 8080` documents the port, and `~2MB` vs `1GB` is the size difference from a full Ubuntu base (MB = megabytes, GB = gigabytes, 1 GB = 1,000 MB).

**.dockerignore / glob patterns** — A file listing paths that should not be sent into the image build: Git history (`.git`), test files (`**/*_test.go` means test files in any folder), docs, secrets files (`.env`) and generated files (`coverage.out`). `*` is a wildcard for "any text". Smaller context means faster builds and no accidental leaks.

**Vulnerability / CVE** — A weakness in software that an attacker could exploit. *(explained fully in "Mental Model" above)*

</details>

CI is the practice of merging code frequently (multiple times per day) and running automated tests on every merge. The goal: detect integration failures immediately, not at the end of a sprint.

**Principles:**
- Every commit on main branch triggers the full CI pipeline
- Pipeline must be fast: engineers wait for CI results. If CI takes 45 minutes, engineers context-switch and lose flow. Target: < 10 minutes for the standard pipeline.
- Pipeline must be reliable: flaky tests are worse than no tests — they train engineers to ignore failures
- Pipeline runs in isolation: no shared state between runs, deterministic

**CI Pipeline stages in order of cost (cheapest first):**

```yaml
# GitHub Actions workflow:
name: CI Pipeline
on:
  push:
    branches: [main, 'feature/**']
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run linter
        run: |
          golangci-lint run ./...      # Go: fast, runs in ~30s
          # or: eslint src/ (Node.js)
          # or: flake8 . (Python)
          # or: ./mvnw checkstyle:check (Java)
    # Fail fast: if lint fails, no point running tests

  unit-test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run unit tests with coverage
        run: |
          go test ./... -race -coverprofile=coverage.out -covermode=atomic
          go tool cover -func=coverage.out | tail -1  # print total coverage
      - name: Coverage gate (fail if < 80%)
        run: |
          COVERAGE=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | sed 's/%//')
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "Coverage $COVERAGE% is below 80% threshold"
            exit 1
          fi
      - uses: codecov/codecov-action@v3  # Upload coverage report
        with:
          files: coverage.out

  integration-test:
    needs: unit-test
    runs-on: ubuntu-latest
    services:  # Spin up dependencies (docker-compose alternative)
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: testdb
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
    steps:
      - uses: actions/checkout@v4
      - name: Run integration tests
        env:
          DB_URL: postgresql://postgres:test@localhost:5432/testdb
          REDIS_URL: redis://localhost:6379
        run: go test ./integration/... -timeout 10m -v

  security-scan:
    needs: unit-test  # parallel with integration-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Dependency vulnerability scan
        run: |
          trivy fs . --severity HIGH,CRITICAL --exit-code 1
          # or: snyk test --severity-threshold=high
          # or: npm audit --audit-level=high (Node.js)
      - name: SAST (Static Application Security Testing)
        run: |
          semgrep --config=auto --severity=ERROR .
          # or: gosec ./... (Go)
          # or: bandit -r . (Python)

  build-push:
    needs: [integration-test, security-scan]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      id-token: write  # for OIDC-based registry auth
    steps:
      - uses: actions/checkout@v4
      - name: Build and push image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ghcr.io/company/payment-service:${{ github.sha }}
            ghcr.io/company/payment-service:latest
          cache-from: type=gha   # GitHub Actions cache → faster builds
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64  # multi-arch (for ARM-based prod)
      
      - name: Container image vulnerability scan
        run: |
          trivy image ghcr.io/company/payment-service:${{ github.sha }} \
            --severity HIGH,CRITICAL --exit-code 1
      
      - name: Sign image (cosign — supply chain security)
        env:
          COSIGN_EXPERIMENTAL: 1
        run: |
          cosign sign ghcr.io/company/payment-service:${{ github.sha }}
          # Generates a transparency log entry (Rekor)
          # Verifiable: anyone can verify the image was signed by this pipeline
      
      - name: Generate SBOM (Software Bill of Materials)
        run: |
          syft ghcr.io/company/payment-service:${{ github.sha }} \
            -o spdx-json > sbom.json
          # SBOM: lists every dependency in the image
          # Used for: compliance, vulnerability tracking, license auditing
```

**Dockerfile best practices for fast, secure builds:**
```dockerfile
# Multi-stage build: separate build environment from runtime image
FROM golang:1.22-alpine AS builder
WORKDIR /app
# Copy go.mod/go.sum first (layer cache: if deps unchanged, no re-download)
COPY go.mod go.sum ./
RUN go mod download
# Copy source after deps (invalidates cache only if source changes)
COPY . .
RUN CGO_ENABLED=0 go build -o payment-service -ldflags="-s -w" ./cmd/server

# Minimal runtime image (no build tools, no shell in production)
FROM gcr.io/distroless/static-nonroot:nonroot
# distroless: no shell, no package manager, no extra binaries
# → smallest attack surface: ~2MB image vs 1GB with Ubuntu base
COPY --from=builder /app/payment-service /payment-service
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/payment-service"]

# Layer optimization:
# - COPY go.mod before source: only re-download deps when go.mod changes
# - .dockerignore: exclude tests, docs, git history
# - --ldflags="-s -w": strip debug symbols (smaller binary)
# - distroless: no CVEs from unnecessary OS packages
```

**.dockerignore — what not to include in the image:**
```
.git
**/*_test.go
docs/
*.md
.env
.env.*
coverage.out
```

### 2. GitOps — Git as the Source of Truth

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**Source of truth** — The one place that is treated as definitely correct. *(explained fully in "Learning Objectives" above)*

**Declarative vs imperative** — *Imperative* means giving step-by-step commands ("start 3 copies, then open port 80"). *Declarative* means describing only the end result you want ("there should be 3 copies with port 80 open") and letting the tool work out the steps. Kubernetes YAML is declarative.
- *Analogy:* telling a taxi driver every turn vs. giving the destination address.

**Immutable / versioned** — *Immutable* means never changed after creation: you make a new version instead of editing the old one. *Versioned* means every version is kept. Together they give Git its trustworthy history.

**Pull vs push model** — In a *push* model an outside system (the CI pipeline) pushes changes into the cluster, so it needs powerful keys to the cluster. In a *pull* model something inside the cluster (ArgoCD) fetches changes from Git, so outsiders never need cluster access.

**Controller / reconcile** — A program that runs in a loop: look at the actual state, compare it with the desired state, and act to remove any difference. To *reconcile* is to do exactly that. Kubernetes itself is built from such loops.

**ArgoCD** — A tool that runs inside Kubernetes, watches a Git repository, and makes the cluster match what Git describes. *(explained fully in "Learning Objectives" above)*

**Separate manifests repo** — Keeping deployment files in their own repository, apart from application code, so that deployment changes have their own reviewers and access rules.

**Kustomize / base / overlays / patch** — A tool built into `kubectl` for customising manifests without copying them. The *base* holds what is common to all environments; each *overlay* (dev, staging, production) lists small *patches* (changes on top, like a different number of replicas). `kustomization.yaml` is the file that lists what to combine.

**Directory tree notation** — The `├──`, `│` and `└──` symbols draw a folder tree: names indented under a folder are inside it. A trailing `/` marks a folder. Text after `#` is a comment. A *repository* (repo) is a project folder tracked by Git.

**deployment.yaml, service.yaml, hpa.yaml, namespaces, RBAC, network-policies** — Typical manifest files. `deployment.yaml` says which image and how many pods. `service.yaml` gives the pods a stable network address. `hpa.yaml` is a *Horizontal Pod Autoscaler*: it adds or removes pods based on load. A *namespace* is a named section of a cluster (like folders) used to separate teams or environments. *RBAC* (Role-Based Access Control) says who may do what. *NetworkPolicies* say which pods may talk to which.

**YAML** — A plain-text format for writing settings, using indentation to show structure. *(explained fully in "The Complete Pipeline" above)*

**apiVersion / kind / metadata / spec** — The four standard top-level fields of every Kubernetes object. `apiVersion` names the version of the API (the set of allowed commands) being used; `kind` says what type of thing it is (here `Application`); `metadata` gives its name and namespace; `spec` holds the details of what you want.

**ArgoCD Application fields** — `project` groups applications with shared rules. Under `source`, `repoURL` is the Git repository, `targetRevision: main` the branch to follow, and `path` the folder inside it. Under `destination`, `server: https://kubernetes.default.svc` is Kubernetes' built-in address for "this same cluster", and `namespace` is where to deploy.

**syncPolicy: automated, prune, selfHeal, allowEmpty** — Rules for syncing. `automated` means no human clicks Sync. `prune: true` deletes things in the cluster that are no longer in Git. `selfHeal: true` reverses any manual change made directly in the cluster, bringing it back to what Git says. `allowEmpty: false` refuses to apply an empty set, so a mistaken empty repo cannot delete everything.

**Drift** — When the real system slowly stops matching what is written down, usually because someone changed it by hand. GitOps detects drift and corrects it.

**syncOptions: CreateNamespace, PrunePropagationPolicy, ApplyOutOfSyncOnly** — Extra settings. `CreateNamespace=true` creates the namespace if it is missing. `PrunePropagationPolicy=foreground` waits until dependent objects are deleted before finishing a delete. `ApplyOutOfSyncOnly=true` only touches resources that actually differ, which is faster.

**Retry with backoff** — If a sync fails, try again: `limit: 5` retries at most 5 times. *Backoff* means waiting longer each time: start at `duration: 5s`, multiply by `factor: 2` (5s, 10s, 20s...) but never wait more than `maxDuration: 3m`. This avoids hammering a system that is struggling. (`s` = seconds, `m` = minutes.)

**Running / Ready (health checks)** — A pod can be *Running* (the program started) but not yet *Ready* (able to serve requests). ArgoCD marks a sync complete only when everything is healthy.

**Shell variable syntax: ${GITHUB_SHA::8}** — In shell, `NAME=value` stores a value, and `$NAME` or `${NAME}` reads it. `${GITHUB_SHA::8}` takes only the first 8 characters of the variable. The quotes keep the result as one piece of text.

**git clone / add / commit / push** — `git clone URL` downloads a copy of a repository; `cd` changes folder; `git add .` marks all changed files to be saved; `git commit -m "message"` saves them with a description; `git push` uploads. The message `chore: update ...` uses a convention where a prefix (`chore`, `feat`, `fix`) says what kind of change it is.

**kustomize edit set image** — A command that changes the image name and tag inside a `kustomization.yaml` for you, in a safe structured way. The chapter contrasts it with fragile text-replacement tricks using `sed`/`awk`.

**[ci skip]** — A convention: writing this in a commit message tells the CI system not to start a pipeline for it. Otherwise the bot's own commit would trigger another run, which would make another commit, and so on forever.

**Credentials / blast radius** — *Credentials* are secrets (passwords, keys, tokens) that prove who you are. *Blast radius* is how much damage would happen if something goes wrong or is hacked. If CI holds keys that can change production, a hacked CI can destroy production; if CI can only write to a Git repo, the damage is limited.

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

</details>

GitOps is a deployment model where the desired state of production is always a Git commit. The cluster is continuously reconciled to match that commit.

**GitOps principles:**
1. **Declarative:** Desired state expressed as declarative configuration (Kubernetes YAML)
2. **Versioned and immutable:** Configuration stored in Git (immutable history)
3. **Pulled, not pushed:** The cluster pulls changes from Git (not pushed by CI)
4. **Continuously reconciled:** A controller (ArgoCD/Flux) continuously ensures actual = desired

**Repository structure:**
```
k8s-manifests/ (separate repo from application code)
├── apps/
│   ├── payment-service/
│   │   ├── base/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── kustomization.yaml
│   │   └── overlays/
│   │       ├── dev/
│   │       │   └── kustomization.yaml  # dev-specific patches
│   │       ├── staging/
│   │       │   └── kustomization.yaml
│   │       └── production/
│   │           ├── kustomization.yaml  # prod-specific patches
│   │           └── hpa.yaml            # prod-only: HPA
│   └── order-service/
│       └── ...
├── infrastructure/
│   ├── namespaces.yaml
│   ├── rbac.yaml
│   └── network-policies.yaml
└── README.md
```

**ArgoCD Application definition:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payment-service-production
  namespace: argocd
spec:
  project: production
  source:
    repoURL: https://github.com/company/k8s-manifests
    targetRevision: main
    path: apps/payment-service/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true         # delete resources removed from git
      selfHeal: true      # revert manual kubectl changes (drift correction)
      allowEmpty: false   # never sync to an empty state (safety guard)
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - ApplyOutOfSyncOnly=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  
  # Health checks: ArgoCD won't mark sync complete until all resources are healthy
  # (Deployment: all pods Running and Ready)
```

**Image promotion workflow (CI → CD):**
```bash
# Part of CI pipeline (after image build and push):
IMAGE_TAG="${GITHUB_SHA::8}"  # first 8 chars of git SHA

# Update image tag in the k8s-manifests repo:
git clone https://github.com/company/k8s-manifests
cd k8s-manifests

# kustomize sets the image tag (no sed/awk hacks):
cd apps/payment-service/overlays/staging
kustomize edit set image \
  payment-service=ghcr.io/company/payment-service:$IMAGE_TAG

git add .
git commit -m "chore: update payment-service to $IMAGE_TAG [ci skip]"
git push

# ArgoCD detects the change → syncs → deploys new version to staging
# [ci skip]: tells CI to not trigger another CI run for this commit
```

**Why "pulled, not pushed" matters:**
```
Push model (traditional):
  CI pipeline: kubectl apply -f deployment.yaml → production cluster
  
  Problems:
  - CI credentials have full cluster access (huge blast radius if CI is compromised)
  - No drift detection: manual kubectl changes go undetected
  - No single source of truth: what's in git ≠ what's in the cluster (maybe)
  - Rollback: re-run old CI job (assumes old job is reproducible)

Pull model (GitOps):
  ArgoCD in the cluster: pulls from git, applies to cluster
  
  Benefits:
  - CI credentials: only write to git repo (limited blast radius)
  - Drift detection: any manual kubectl change is detected and reverted (selfHeal)
  - Audit: git log is the audit log. Who deployed what = who made the git commit.
  - Rollback: git revert → ArgoCD syncs old state. Clean, atomic, auditable.
```

### 3. Deployment Strategies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Deployment strategy** — A planned method for replacing the running version with a new one. Different strategies trade speed, safety and cost differently. Three main ones follow: blue-green, canary and feature flags.

**Zero-downtime deployment** — Releasing without any moment when the service is unavailable to users.

**Deploy / deployment** — To put a new version of software onto the servers so it starts doing real work. *(explained fully in "Importance" above)*

**Traffic** — The flow of requests (messages asking for something) arriving at a service from its users or from other services. *(explained fully in "Prerequisites" above)*

</details>

#### Blue-Green Deployment

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Blue-green deployment** — Running two full copies of production: "blue" (current) and "green" (new). *(explained fully in "Learning Objectives" above)*

**Environment (dev / staging / production)** — A separate, complete copy of the system for a particular purpose. *(explained fully in "The Complete Pipeline" above)*

**Load balancer** — A machine or program that sits in front of several copies of a service and spreads incoming requests among them. It can also be told to send everything to a different set of copies.
- *Analogy:* a receptionist directing visitors to whichever clerk is free.

**Percentage of traffic** — "v1 100%, v2 0%" means every request is served by v1. During a release the numbers move, e.g. 90/10, adding up to 100%.

**Kubernetes Service / selector / label** — A *label* is a name tag (like `version=v2`) stuck onto a pod. A *Service* is a stable address that forwards to all pods whose labels match its *selector*. Changing the selector from `v1` to `v2` redirects everyone at once.

**kubectl patch (-p JSON)** — `kubectl patch service payment-service -p '{...}'` edits an existing object by supplying a small JSON snippet (JSON is a text data format with `{ }` for objects and `"key": value` pairs), here changing the selector to `version: v2`.

**Zero-downtime deployment** — Releasing without any moment when the service is unavailable to users. *(explained fully in "3. Deployment Strategies" above)*

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**2× infrastructure** — "Twice the infrastructure": both the blue and green copies run at the same time, so you pay for double the machines for a while.

**Database schema / schema change** — The schema is the design of a database: which tables exist and which columns each has. A *schema change* (migration) alters that design, say by adding a column. The old version of the program may not understand the new design.

**Expand-contract pattern** — A safe way to change a database in two phases. *Expand*: add the new column or table while keeping the old one, so both v1 and v2 work. *Contract*: later, once nothing uses the old one, remove it. This allows rollbacks. (Chapter 12 covers it in depth.)

**Session / session affinity** — A *session* is a remembered conversation with one user (for example, they are logged in). If it is stored on one particular server ("affinity", sticky to it), moving users to a different server loses it, and they are logged out.

**Trade-off** — A situation where improving one thing costs you another. *(explained fully in "Learning Objectives" above)*

**✅ and ❌** — Visual shorthand used in this chapter: ✅ marks an advantage, ❌ a drawback.

</details>

Two identical environments: Blue (current production) and Green (new version). Switch traffic instantaneously.

```
Before deployment:
  Blue (v1): 100% of traffic
  Green (v2): deployed, idle, fully tested

Switch:
  Load balancer: route 100% → Green
  Instant: no gradual rollout, no partial traffic split
  Blue: still running (not terminated yet)

On success:
  Blue: terminated (or kept as rollback target)

On failure:
  Load balancer: route 100% → Blue (instant rollback, ~5 seconds)
  Green: investigate and fix

Kubernetes implementation:
  Service selector: change label selector from app=v1 to app=v2
  kubectl patch service payment-service \
    -p '{"spec":{"selector":{"version":"v2"}}}'
  → 100% instant traffic switch

Trade-offs:
  ✅ Zero-downtime deployment (traffic switches instantly)
  ✅ Instant rollback (switch selector back)
  ✅ Full production testing before switch (green runs full-stack tests)
  ❌ Requires 2× infrastructure (blue and green both running)
  ❌ Database schema changes are dangerous:
     If v2 changes DB schema, and you roll back to v1: v1 may not understand v2's schema
     Mitigation: expand-contract pattern (Chapter 12) — schema changes backward-compatible
  ❌ Session affinity: if users have sessions on Blue, they're lost after switch
```

#### Canary Deployment

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Percentage of traffic** — "v1 100%, v2 0%" means every request is served by v1. *(explained fully in "Blue-Green Deployment" above)*

**Replica** — One running copy of a program. "9 replicas of v1 and 1 of v2" means ten copies in total, so about 10% of requests go to v2 when requests are spread evenly.

**Service mesh** — An extra layer (often small helper programs next to each pod) that controls and observes how services talk to each other. *(explained fully in "Prerequisites" above)*

**kube-proxy** — The Kubernetes component that spreads requests among pods. It chooses roughly at random, so the split is only approximate, unlike a mesh that can send exactly 10%.

**Istio VirtualService** — *Istio* is a popular service mesh. A *VirtualService* is its rule object that says how traffic is divided, e.g. 95% to v1 and 5% to v2.

**Flagger** — A tool that automates canary releases on Kubernetes. *(explained fully in "The Complete Pipeline" above)*

**Metric** — A number measured over time that describes how a system is doing, for example requests per second, how many requests failed, or how much memory is used. *(explained fully in "Prerequisites" above)*

**Error rate** — The share of requests that fail, as a percentage. *(explained fully in "The Complete Pipeline" above)*

**Prometheus query language: rate, [1m], status!~"2.."** — The Flagger examples are queries in PromQL (the language of *Prometheus*, a popular metrics tool). `http_requests_total{version="v2"}` is a counter of requests, filtered by label. `status!~"2.."` means "status does not match the pattern 2xx" (HTTP status codes starting with 2 mean success). `rate(x[1m])` converts a growing counter into "per second" over the last 1 minute. Dividing failed requests by all requests gives the error rate.

**Latency / p99** — *Latency* is how long a request takes. *p99* is the 99th percentile: 99% of requests are faster than this value, and 1% are slower, so it describes the slow tail. `histogram_quantile(0.99, ...)` computes it from *histogram buckets* (counters of how many requests fell in each time range). "p99 < 500ms" means 99% of requests finish in under half a second (`ms` = milliseconds, one thousandth of a second).

**Flagger config keys: canaryWeight, stepWeight, threshold, interval, analysis, thresholdRange** — Settings that drive the rollout. `canaryWeight: 5` is the starting percent; `stepWeight: 10` the increase per step; `interval: 1m` how often to check; `analysis.metrics` lists what to measure, with `thresholdRange` giving the allowed `min` or `max`. `request-success-rate` min 99 means at least 99% of requests must succeed. *Note:* in real Flagger, `threshold` is the number of failed checks allowed before rollback (not the number needed to advance), and `canaryWeight` is not a standard key (`stepWeight` and `maxWeight` are). Treat the chapter's block as a simplified sketch.

**Automated rollback** — A rollback that software performs by itself the moment it detects bad numbers, with no human needed. *(explained fully in "Learning Objectives" above)*

</details>

Route a small percentage of traffic to the new version. Monitor. Expand gradually.

```
Canary progression:
  v1: 100%
  v1:  99%, v2: 1%   → monitor 5 minutes
  v1:  90%, v2: 10%  → monitor 10 minutes
  v1:  75%, v2: 25%  → monitor 10 minutes
  v1:  50%, v2: 50%  → monitor 10 minutes
  v1:   0%, v2: 100% → deployment complete

Kubernetes implementation (via Istio VirtualService + Flagger):
  See Chapter 15 for the mesh-based canary.
  
  Without mesh: proportional replicas:
  v1: 9 replicas, v2: 1 replica → ~10% canary
  (Less precise: kube-proxy distributes randomly, not exactly 10%)

Flagger (automated progressive delivery):
  Analyzes metrics every 60 seconds:
    error_rate = rate(http_requests_total{version="v2",status!~"2.."}[1m]) /
                 rate(http_requests_total{version="v2"}[1m])
    
    latency_p99 = histogram_quantile(0.99,
                    rate(http_request_duration_seconds_bucket{version="v2"}[1m]))
  
  If error_rate < threshold AND latency < threshold:
    Increment canary weight by stepWeight (e.g., 10%)
  
  If error_rate > threshold OR latency > threshold:
    Rollback: weight → 0%, alert, mark canary as failed
  
  Configuration:
    canaryWeight: 5      # start at 5%
    stepWeight: 10       # increment by 10% each step
    threshold: 5         # 5 analysis intervals to increment
    interval: 1m         # analyze every 1 minute
    analysis:
      metrics:
        - name: request-success-rate
          thresholdRange:
            min: 99      # 99% success rate required
          interval: 1m
        - name: request-duration
          thresholdRange:
            max: 500     # p99 < 500ms
          interval: 1m
```

#### Feature Flags — Decoupling Deploy from Release

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Feature flag** — An on/off switch inside the code that decides whether a feature is active. *(explained fully in "Learning Objectives" above)*

**Kill switch** — A feature flag whose purpose is to be flipped off in an emergency, instantly disabling a risky feature.

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**A/B testing** — Showing version A to half the users and version B to the other half, then measuring which one performs better (e.g. conversion rate: the share of visitors who buy).

**Trunk-based development** — A working style in which everyone merges small changes into the single main branch ("the trunk") frequently, instead of keeping long-lived branches. Unfinished features are hidden behind a flag so main stays releasable.

**OpenFeature / LaunchDarkly / Unleash / Flagsmith** — *OpenFeature* is an open standard describing how code asks a flag system for a value, so you can swap vendors. *LaunchDarkly*, *Unleash* and *Flagsmith* are services (commercial or open-source) that store flags and rules. "Provider-agnostic" means it works with any of them, like a universal plug adapter.

**Java code in the example** — `@Inject` asks the framework (Spring) to supply an object automatically. `OpenFeatureClient client;` declares a variable that holds the flag client. `public PaymentResult processPayment(PaymentRequest request)` defines a method (a named action) that takes a payment request and returns a result. `boolean` is a true/false value. `client.getBooleanValue("new-payment-processor", false, context)` asks "is this flag on?", and `false` is the default if the flag system is unavailable. `EvaluationContext.builder().userId(...).attributes(Map.of(...)).build()` assembles facts about the user (their ID, tier and country) so rules can target them. `if (useNewProcessor) { return ... }` chooses the new code path; otherwise it falls through to the legacy one. *Spring* is a very popular Java framework.

**Targeting rules / rollout percentage** — Rules that decide who gets a feature: for example "premium users first, then 10% of everybody else". Rules are checked top to bottom; `Default: false` applies if none match.

**Flag evaluation / SDK** — *Evaluation* is working out the flag's value for one user. An *SDK* (Software Development Kit) is a library from the vendor. Evaluating remotely adds a network round trip (1-5 ms); evaluating locally with rules cached in memory is nearly free.

**Trade-off** — A situation where improving one thing costs you another. *(explained fully in "Learning Objectives" above)*

**Flag debt / hygiene / combinatorial explosion** — *Flag debt* is the clutter left by flags that never get cleaned up. *Hygiene rules* (owner, expiry, removal within 2 sprints) keep that in check. *Combinatorial explosion* means that with N flags there are 2 to the power N combinations (10 flags = 1,024), so nested flags make behaviour impossible to test fully.

**if statement** — Code structure meaning "if this is true, do A; otherwise do B". Every flag adds at least one.

</details>

Feature flags separate the deployment event (code in production) from the release event (feature enabled for users).

```
Use cases:
  1. Kill switch: deploy new payment processor, feature flag off.
     On bug: flip flag off → instant rollback without deployment.
  
  2. Progressive rollout: enable for 1% of users → 10% → 100% (no redeployment)
  
  3. A/B testing: 50% users get feature A, 50% get feature B → measure conversion rate
  
  4. Trunk-based development: merge incomplete features behind a flag.
     Main branch always deployable (flag keeps incomplete feature hidden).

OpenFeature (open standard for feature flags):
  Provider-agnostic API → pluggable backends (LaunchDarkly, Unleash, Flagsmith, self-hosted)

Implementation (Java / Spring):
  @Inject
  OpenFeatureClient client;
  
  public PaymentResult processPayment(PaymentRequest request) {
    boolean useNewProcessor = client.getBooleanValue(
      "new-payment-processor",
      false,  // default: off
      EvaluationContext.builder()
        .userId(request.getUserId())    // user-level targeting
        .attributes(Map.of(
          "tier", request.getUserTier(),
          "country", request.getCountry()
        ))
        .build()
    );
    
    if (useNewProcessor) {
      return newPaymentProcessor.process(request);
    }
    return legacyPaymentProcessor.process(request);
  }

Flag evaluation (LaunchDarkly targeting rules):
  Rule 1: if user.tier = "premium" → true (enable for premium users first)
  Rule 2: if rollout = 10% of remaining users → true (10% of non-premium users)
  Default: false

Trade-offs of feature flags:
  ✅ Instant rollback (flag off = feature off, no deployment)
  ✅ Progressive rollout without mesh traffic splitting
  ✅ A/B testing without infrastructure changes
  ❌ Code complexity: every flag = one if-statement + eventual cleanup burden
  ❌ Flag debt: flags that are never cleaned up → spaghetti code
  ❌ Flag evaluation adds latency (if evaluated remotely: 1-5ms per request)
      Mitigation: local evaluation with SDK (rules cached in memory)

Flag hygiene rules:
  Every flag has an owner and expiry date.
  Flag removed from code within 2 sprints of full rollout.
  Flag count in production > 50: flag debt alert.
  Never nest feature flags (flag inside flag → combinatorial explosion).
```

### 4. Rollback Strategies

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**git log / git revert / audit trail** — `git log` lists the history of commits (who, when, why). *(explained fully in "GitOps Flow" above)*

**kubectl** — The command-line tool used to talk to a Kubernetes cluster ("kube control"). *(explained fully in "GitOps Flow" above)*

**ReplicaSet / rollout history** — A *ReplicaSet* is the Kubernetes object that keeps a set number of identical pods of one version alive. When a Deployment changes version, it creates a new ReplicaSet and keeps the old one, which is why `kubectl rollout undo` can switch back quickly. `kubectl rollout history` lists past versions with a REVISION number and a CHANGE-CAUSE note.

**kubectl rollout undo (-n, --to-revision)** — `kubectl rollout undo deployment/payment-service -n production` reverts to the previous version. `-n production` selects the namespace; `--to-revision=1` picks a specific older revision. Because it bypasses Git, GitOps will see drift and (with `selfHeal`) put the bad version back unless Git is reverted too.

**Drift** — When the real system slowly stops matching what is written down, usually because someone changed it by hand. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Feature flag** — An on/off switch inside the code that decides whether a feature is active. *(explained fully in "Learning Objectives" above)*

**SDK polls every 30s / webhook push** — The flag library asks the flag server for updates every 30 seconds, or the server pushes them instantly through a webhook (an automatic message).

**Service mesh** — An extra layer (often small helper programs next to each pod) that controls and observes how services talk to each other. *(explained fully in "Prerequisites" above)*

**Istio VirtualService** — *Istio* is a popular service mesh; a *VirtualService* is its rule object that sets how traffic is divided (e.g. 95% v1, 5% v2). *(explained fully in "Canary Deployment" above)*

**Flagger** — A tool that automates canary releases on Kubernetes. *(explained fully in "The Complete Pipeline" above)*

**Automated rollback** — A rollback that software performs by itself the moment it detects bad numbers, with no human needed. *(explained fully in "Learning Objectives" above)*

**Time notation (~90 seconds, < 10 seconds)** — `~` means approximately, `<` means "less than" and `>` "greater than". Rollbacks are measured in seconds or minutes because every minute of a bad release hurts users.

**On-call** — A rota in which an engineer must be reachable (often by phone alarm, even at 2 AM) to respond if the live system breaks. *(explained fully in "Why This Matters" above)*

**Alert / post-rollback steps** — An *alert* is an automatic notification (page, message) sent to the on-call engineer. After a rollback the team keeps the failed version for study, finds the metric that triggered it and the underlying bug, then retries with a new canary.

</details>

**Fast rollback is not optional — it is a primary design constraint.**

```
Strategy 1: GitOps revert (standard)
  git revert <deploy-commit>     # creates a new commit reverting the image tag
  git push                       # ArgoCD syncs → old image deployed
  Time: ~3 minutes (git push + ArgoCD sync + pod rollout)
  
Strategy 2: Kubernetes rollout undo (emergency)
  kubectl rollout undo deployment/payment-service -n production
  # Kubernetes reverts to previous ReplicaSet (previous image tag stored in rollout history)
  # No git change → ArgoCD will detect drift and re-apply git state (unless selfHeal=false)
  Time: ~90 seconds (immediate pod replacement)
  
  Rollout history:
  kubectl rollout history deployment/payment-service -n production
  # REVISION  CHANGE-CAUSE
  # 1         deploy sha-a1b2c3d (previous)
  # 2         deploy sha-e4f5g6h (current)
  kubectl rollout undo deployment/payment-service --to-revision=1 -n production

Strategy 3: Feature flag disable (instant — no deployment)
  Toggle flag off in LaunchDarkly/Unleash → evaluates to false in SDK
  Time: < 30 seconds (SDK polls flag service every 30s, or webhook push)
  
Strategy 4: Traffic shift (mesh canary)
  FlaggerCanary: rollback weight to 0% for v2
  Time: < 10 seconds (VirtualService update propagated by Istio)

Automated rollback (Flagger):
  Flagger monitors metrics during canary.
  If threshold exceeded: automatically sets canary weight = 0%.
  No human in the loop. Time to rollback: < 60 seconds from metric breach.
  
Post-rollback:
  1. Alert oncall: "Canary rolled back automatically. Reason: error_rate=4.2% > threshold=1%"
  2. Preserve the canary version for investigation (don't delete)
  3. Analyze: what metric triggered rollback? What was the bug?
  4. Fix, re-deploy with a new canary
```

### 5. Environment Strategy

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Environment (dev / staging / production)** — A separate, complete copy of the system for a particular purpose. *(explained fully in "The Complete Pipeline" above)*

**Staging environment** — A practice copy of production where a new version is tried out with test data before real users get it. *(explained fully in "Intuition" above)*

**Deploy gate / quality gate** — A checkpoint in a pipeline that must pass before the release continues. *(explained fully in "Learning Objectives" above)*

**Ephemeral / preview environment** — A temporary, throw-away environment created automatically for one pull request and deleted when it is merged or closed. Reviewers can try the exact change in a real running copy.

**Namespace** — A named section of a Kubernetes cluster that groups related things, like a folder. A preview environment gets its own namespace so it cannot interfere with others.

**QA / load testing** — *QA* (Quality Assurance) is testing done to find defects before release. *Load testing* means deliberately sending lots of requests to see how a system copes under heavy use.

**Internal URL / DNS** — `payment-service-pr-123.dev.company.internal` is a name only reachable inside the company's network. DNS (Domain Name System) is the internet's phone book turning such names into machine addresses.

**Garbage-collected namespace** — Cleanup is automatic: deleting the namespace removes everything inside it. *Garbage collection* is a general term for automatic removal of things no longer needed.

**github.event.pull_request.number** — A placeholder filled by GitHub with the pull request's number, used here to give each preview environment a unique name.

**Promotion model / build once** — *Promoting* means moving the very same, unchanged image through dev, then staging, then production. Only configuration differs between environments, so what you tested is exactly what you run.

**Immutable / versioned** — *Immutable* means never changed after creation: you make a new version instead of editing the old one. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Build-time vs runtime configuration** — *Build-time* settings are baked into the image when it is built (changing them needs a new image); *runtime* settings are supplied when it starts (e.g. through environment variables). The chapter says: use runtime.

**Kustomize / base / overlays / patch** — A tool built into `kubectl` for customising manifests without copying them. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Placeholder / replicas patch** — A stand-in value (`PLACEHOLDER`) in the base file which an overlay replaces. Overlays can also set `replicas: 20` for production vs `replicas: 1` for dev, since production needs far more capacity.

**Replica** — One running copy of a program. *(explained fully in "Canary Deployment" above)*

</details>

```
Environments:
  dev        → auto-deployed on every merge to main
  staging    → auto-deployed after dev passes, integration tests run
  production → manual approval gate + progressive delivery

Ephemeral environments (preview environments):
  Each PR: CI spins up an ephemeral namespace in the dev cluster
  URL: payment-service-pr-123.dev.company.internal
  
  Use cases:
    - QA testing on the actual PR code
    - Designer review of UI changes
    - Load testing on a specific branch
  
  Cleanup: ephemeral env auto-deleted when PR is merged or closed
  
  Implementation (GitHub Actions + ArgoCD):
    on: pull_request
    - Deploy to namespace: payment-service-pr-${{ github.event.pull_request.number }}
    - Comment PR with URL: "Preview deployed: https://pr-123.dev..."
    
    on: pull_request closed
    - Delete ArgoCD Application for namespace
    - Namespace garbage-collected

Promotion model:
  Image built once (immutable artifact with git SHA tag)
  Promoted through environments (same image, different config)
  
  NEVER:
    - Rebuild the image per environment (different binary = untested code)
    - Parameterize build-time config (env-specific config → runtime env vars)
  
  Kustomize overlay per environment:
    base: deployment.yaml (image: payment-service:PLACEHOLDER)
    overlays/dev/kustomization.yaml: image: payment-service:sha-a1b2c3d
    overlays/prod/kustomization.yaml: image: payment-service:sha-a1b2c3d (same image!)
    overlays/prod/patch-replicas.yaml: replicas: 20 (prod has more replicas)
    overlays/dev/patch-replicas.yaml: replicas: 1 (dev has fewer replicas)
```

### 6. Supply Chain Security

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Supply chain security** — Protecting every step between writing code and running it (the libraries you download, the build machines, the stored images) from tampering. *(explained fully in "Learning Objectives" above)*

**SolarWinds attack / attack vector** — In 2020 attackers broke into the build system of the software company SolarWinds and slipped malicious code into a legitimate update, which thousands of customers then installed. An *attack vector* is a route an attacker uses to get in; the lesson is that your build pipeline is one.

**Tampering / integrity** — *Tampering* is unauthorised modification. *Integrity* is the guarantee that something is exactly what its creator made. Supply chain security aims to prove integrity from source code to running container.

**Artifact** — A file or package produced by a build that gets stored and later deployed, for example a container image. *(explained fully in "Mental Model" above)*

**SLSA provenance** — *Provenance* is a record of where something came from and how it was made (which code, which build machine). *(explained fully in "Learning Objectives" above)*

**Hermetic build** — A build that depends on nothing but declared, fixed inputs (no "whatever happened to be installed on the machine"), and has no internet surprises. Same inputs, same output, every time.

**SLSA levels 1-4** — A ladder of increasing trust. L1: a record of how the artifact was built exists. L2: that record is cryptographically signed. L3: the build runs on a hardened platform that builders cannot tamper with. L4 (in the original version): extra rules such as two-person review and fully reproducible builds. *Note:* the current SLSA version (1.0) has only the Build track levels 1-3; the chapter describes the earlier draft.

**Digital signature / signed image** — A piece of data, created with a secret key, that proves who made something and that it has not been changed since. *(explained fully in "Learning Objectives" above)*

**Private / public key** — Two linked secrets used in signing. The *private key* signs and must be kept secret; the matching *public key* can be shared and lets anyone check the signature but not forge one.
- *Analogy:* your handwritten signature (hard to copy) vs. a copy of your specimen signature kept at the bank to compare against.

**OIDC / permissions** — *OIDC* lets one system prove its identity to another with a short-lived signed token instead of a stored password; `permissions:` limits what a job may do (least privilege). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**cosign / Sigstore / Rekor / keyless signing** — *cosign* digitally signs container images (project: Sigstore). *Rekor* is the public append-only log of signatures; *keyless* signing proves identity through the build job's OIDC token instead of a private key. Note: `COSIGN_EXPERIMENTAL` is no longer needed in cosign 2.x. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Fulcio / certificate authority** — A *certificate authority* issues certificates, which are statements that "this identity owns this key". *Fulcio* is Sigstore's authority that issues short-lived certificates based on who you prove you are (via OIDC), so engineers never need to store a long-lived private key.

**OIDC identity / signer identity** — The "who" in a signature, for example "this GitHub Actions workflow in our organisation". Verifying a signature also means checking that this identity is the one you expect.

**Append-only log** — A record where new entries can be added but old ones never changed or deleted, which makes it trustworthy as evidence.

**cosign verify** — The command that checks an image's signature: that it exists in Rekor, that it was made by the expected identity, and that the image was not modified after signing.

**Admission webhook / policy enforcement** — Kubernetes lets an *admission webhook* inspect every new object just before it is created and accept or reject it. *Policy enforcement* means using that to apply company rules automatically. *OPA Gatekeeper* and *Kyverno* are tools for writing such policies. Here the rule: every pod must use a signed image.

**Kyverno policy fields** — `kind: ClusterPolicy` is a rule for the whole cluster. `match.resources.kinds: ["Pod"]` says it applies to pods. `verifyImages` checks signatures of images whose name matches `imageReferences` (`ghcr.io/company/*`, where `*` is a wildcard). `attestors ... keyless` says the signature must come from the stated `subject` (the exact workflow file and branch `refs/heads/main`) issued by the stated `issuer` (GitHub's token service). Anything else is rejected.

**SBOM (Software Bill of Materials)** — A complete ingredient list of a program: every library and component inside it, with versions. *(explained fully in "Learning Objectives" above)*

**Log4Shell / log4j** — *log4j* is a very widely used Java logging library. In December 2021 a critical hole (Log4Shell) was found that let attackers run code on servers. Companies urgently had to find every place they used it.

**grep** — A command that searches text for a word. "grep log4j from all SBOMs" means search every stored ingredient list for "log4j".

**syft / spdx-json / redirect** — *syft* lists everything inside an image to produce an SBOM (`-o spdx-json` chooses the format, `> sbom.json` saves it to a file). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**cosign attach sbom** — Stores the ingredient list alongside the image in the registry so it can always be found.

**grype / NVD / GHSA / OSV** — *grype* scans an SBOM or image and compares each component against vulnerability databases: the *NVD* (US National Vulnerability Database), *GHSA* (GitHub Security Advisories) and *OSV* (Open Source Vulnerabilities). `--fail-on high` makes it return failure if anything rated high or worse is found, stopping the pipeline.

**Vulnerability / CVE** — A weakness in software that an attacker could exploit. *(explained fully in "Mental Model" above)*

</details>

**The SolarWinds lesson:** Build systems are attack vectors. An attacker who compromises your CI pipeline can inject malicious code into your production artifacts. Supply chain security ensures:
- The artifact you deploy is exactly what was built from the code you reviewed
- No unauthorized modification between source code and running container

```
SLSA (Supply-chain Levels for Software Artifacts):
  Level 1: Provenance generated (build + source info in metadata)
  Level 2: Signed provenance (cryptographically signed by build system)
  Level 3: Hardened build platform (no credential access, hermetic build)
  Level 4: Two-person review, hermetic reproducible builds

Sigstore (cosign + rekor + fulcio):
  cosign sign <image>:
    Generates a signature using the CI service's OIDC identity (GitHub Actions, etc.)
    Uploads signature to Rekor (transparency log — public, append-only)
    No private key management needed (keyless signing via OIDC)
  
  cosign verify <image>:
    Checks Rekor for signature
    Verifies the signer identity (must be from our GitHub org, our workflow)
    Fails if image was modified after signing

Policy enforcement (OPA Gatekeeper / Kyverno):
  Kubernetes admission webhook: every new pod must have a signed image.
  
  Kyverno policy:
    apiVersion: kyverno.io/v1
    kind: ClusterPolicy
    metadata:
      name: verify-image-signature
    spec:
      rules:
        - name: check-signature
          match:
            resources:
              kinds: ["Pod"]
          verifyImages:
            - imageReferences:
                - "ghcr.io/company/*"
              attestors:
                - entries:
                    - keyless:
                        subject: "https://github.com/company/payment-service/.github/workflows/ci.yaml@refs/heads/main"
                        issuer: "https://token.actions.githubusercontent.com"
          # → Rejects any pod using an unsigned image or signed by a different workflow
```

**SBOM (Software Bill of Materials):**
```
Why SBOM:
  Log4Shell (2021): critical vulnerability in log4j.
  Organizations scrambled to answer: "Do we use log4j anywhere?"
  Without SBOM: manual audit of every repo, taking days.
  With SBOM: automated query: grep log4j from all SBOMs → affected services identified in minutes.

Generating SBOM:
  syft <image> -o spdx-json > sbom.json
  # Output: list of every OS package, language library, version
  
  Attach to image:
  cosign attach sbom --sbom sbom.json <image>
  
  Scan SBOM for vulnerabilities:
  grype sbom:./sbom.json --fail-on high
  # Matches SBOM packages against CVE databases (NVD, GHSA, OSV)
  # Fails pipeline if high/critical CVEs found
```

### 7. Pipeline Performance Optimization

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Parallelism / wall time** — Running independent tasks at the same time instead of one after another. *Wall-clock time* is the real time on the clock until everything is done. With tasks of 2, 3 and 5 minutes in parallel, total wait is 5 minutes, not 10.
- *Analogy:* three people each washing a different pile of dishes at once.

**Cache / hit rate** — A stored copy of something expensive to produce so it can be reused. A *cache hit* means the stored copy was found and used; a *miss* means it had to be recreated. A 95% hit rate means 19 of 20 runs skipped the work.

**Layer / layer cache** — Each Dockerfile instruction produces a *layer*. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**actions/cache / S3 / restore speed** — A GitHub Actions feature that saves and restores folders (like downloaded libraries) between runs. *S3* is Amazon's cloud file storage. "~100 MB/s" means about 100 megabytes of data per second.

**Bazel / Turborepo / Nx / monorepo** — *Bazel* (from Google) is a build tool that tracks exactly which files each output depends on, so it rebuilds and re-tests only what changed. *Turborepo* and *Nx* do similar things for JavaScript projects. A *monorepo* is one repository holding many projects.

**Hermetic build** — A build that depends on nothing but declared, fixed inputs (no "whatever happened to be installed on the machine"), and has no internet surprises. *(explained fully in "6. Supply Chain Security" above)*

**Test splitting / sharding / runner** — Splitting one large test suite into *shards* (pieces) and running each on its own runner machine in parallel. `--shard=1/4` means "I am piece 1 of 4". Four runners of 5 minutes each finish in 5 minutes instead of 20.

**Smart test selection / diff / dependency graph** — A *diff* is the list of exactly which lines a commit changed. A *dependency graph* maps which code uses which. Combining them lets the tool run only the tests that could be affected by the change.

**Self-hosted runners / vCPU / RAM / pricing** — *Hosted* runners are machines GitHub rents you per minute (2 vCPU = two virtual processor cores, 7 GB of RAM, memory, at $0.008 per minute, i.e. 0.8 US cents). *Self-hosted* runners are machines you provide (e.g. cloud machines at AWS EC2 or Google GCE), which can be larger and much cheaper if heavily used.

**Arm64 / Apple Silicon** — A family of processors (ARM) known for low power and cost; Apple's Mac chips are ARM too. Building images for ARM natively on ARM runners avoids slow emulation and is cheaper.

**Multi-arch (multi-architecture)** — An image built for more than one *CPU architecture*, meaning more than one family of processor design. *(explained fully in "The Complete Pipeline" above)*

</details>

A slow CI pipeline kills developer productivity. Common optimizations:

```
1. Parallelism:
   lint, unit-test, security-scan: run in parallel (no dependency between them)
   integration-test: can run parallel to lint (but needs unit-test to pass first)
   
   Time without parallelism: 2 + 5 + 3 + 5 = 15 minutes
   Time with parallelism:    max(2, 3, 5) + 5 = 10 minutes (if int-test is parallel)
   Actually: lint(30s) → unit(2m) || security(3m) → integration(5m) → build(3m)
   Total: 0:30 + 2:00 + 5:00 + 3:00 = 10:30 minutes

2. Caching:
   Dependency cache: go mod download cached across runs (hit rate: 95%)
   Docker layer cache: go.mod layer cached unless dependencies change
   Test result cache: if source files unchanged, skip tests (pytest-cache, Go test cache)
   
   Tools:
     GitHub Actions: actions/cache → S3-backed cache (~100 MB/s restore speed)
     Bazel: hermetic, distributed, fine-grained caching (Google's approach)
     Turborepo (Node.js monorepos): only rebuild changed packages

3. Test splitting:
   If integration tests take 20 minutes: split across 4 runners
   --shard=1/4, --shard=2/4, --shard=3/4, --shard=4/4
   Each runner: 5 minutes. Total wall time: 5 minutes.
   Tools: pytest-split, Jest --shard, Go test list + split

4. Smart test selection:
   Instead of running all tests on every commit: run only tests affected by the diff.
   Tools: Bazel (dependency graph → minimal affected tests), pytest-svn-changed, Nx

5. Self-hosted runners:
   GitHub-hosted runners: 2 vCPU, 7 GB RAM ($0.008/minute)
   Self-hosted runners: 16 vCPU, 64 GB RAM (your EC2/GCE cost — 5-10× cheaper for heavy usage)
   Arm64 runners: 2× cheaper for ARM-native builds (Apple Silicon containers)
```

### 8. The Twelve-Factor App — Deployment Portability

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Twelve-Factor App** — A list of twelve design rules (written by Heroku, a hosting company, in 2012) for building programs that are easy to deploy and run anywhere. *(explained fully in "Learning Objectives" above)*

**Heroku** — A cloud hosting company (platform-as-a-service) that popularised the idea of simply "pushing code" and having it run. Its engineers wrote the Twelve-Factor guidelines in 2012. "Factor" here just means "rule".

**Portability** — How easily something can be moved between environments (your laptop, a test setup, a cloud provider) and still work. *(explained fully in "Learning Objectives" above)*

**Configuration (config) / misconfiguration** — *Configuration* is the set of settings a program reads when it starts, such as which database to connect to, how many workers to use, or which feature to enable. *(explained fully in "Why This Matters" above)*

**Hardcoded vs injected** — *Hardcoded* means a value is typed directly into the code (changing it needs a new build). *Injected* means it is supplied from outside when the program starts.

**os.getenv("DATABASE_URL")** — A line of Python that reads the environment variable named `DATABASE_URL` and uses it. `const DB_URL = "..."` (BAD) shows a constant fixed in code. The Roman numerals (III, IV, VI, IX, XI) are the numbers of the factors in the original list.

**ConfigMap / Secret / envFrom** — Kubernetes objects. A *ConfigMap* stores non-sensitive settings; a *Secret* stores sensitive ones (passwords). `envFrom` with `configMapRef` and `secretRef` loads all their entries into the container as environment variables.

**env / environment variable** — An *environment variable* is a named setting given to a program from outside (e.g. `DB_URL=...`); `env:` sets them in a workflow. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Backing service / RDS** — Any external resource a program uses: a database, cache, message queue. *RDS* is Amazon's managed database. If the program only knows an address, you can switch from a local test database to RDS by changing that address.

**Database** — A program that stores information in an organised way so it can be saved, searched and updated reliably, such as a table of customers and orders. *(explained fully in "Why This Matters" above)*

**Stateless / share-nothing** — A program that keeps nothing important in its own memory or disk between requests; everything lives in external services (database, Redis, S3). Any copy can be killed and replaced without losing data.
- *Analogy:* a cashier who writes every order in the shared system rather than remembering it, so any cashier can take over.

**Pod** — The smallest unit Kubernetes runs: one container (sometimes a few that work closely together) running on one machine. *(explained fully in "Prerequisites" above)*

**Disposability / graceful shutdown / SIGTERM** — Programs should start fast and stop cleanly. *SIGTERM* is the polite "please stop" signal Kubernetes sends. A *graceful shutdown* stops taking new requests, *drains* (finishes) requests already in progress, then exits. A *readiness probe* is Kubernetes' periodic check that decides when a pod may receive traffic; it should pass within about 30 seconds.

**Logs as event streams / stdout / stderr** — A *log* is a running diary of what a program did. *stdout* and *stderr* are the two standard places a program prints to. The rule: just print there; Kubernetes collects it. *Fluentd* and *Vector* are tools that ship logs onward to storage/search systems such as *Elasticsearch*, *CloudWatch* or *Datadog*. *Log rotation* (archiving old log files) is no longer the app's problem.

</details>

The Twelve-Factor App methodology (Heroku, 2012) defines principles for building applications that are portable, deployable, and operable in modern CI/CD environments. The deployment-relevant factors:

```
III. Config — store config in the environment, not in the code
  BAD:  const DB_URL = "postgresql://prod.internal:5432/payments"  (hardcoded!)
  GOOD: DB_URL = os.getenv("DATABASE_URL")  (injected at runtime)
  
  In Kubernetes: ConfigMap (non-sensitive) + Secret (sensitive) → env vars
  envFrom:
    - configMapRef:
        name: payment-service-config
    - secretRef:
        name: payment-service-secrets
  
  Why: same image deployed to dev/staging/prod, different config injected.
       Never rebuild to change a connection string.

IV. Backing services — treat databases, caches, queues as attached resources
  The application doesn't know if PostgreSQL is local or RDS.
  It connects via DATABASE_URL. Swapping implementations: change the URL.
  Enables: easy testing with local PostgreSQL, production with RDS.

VI. Processes — execute as stateless, share-nothing processes
  No local state stored between requests (no files, no in-process cache that matters).
  All state in backing services (DB, Redis, S3).
  Why: any pod can be killed and replaced. Stateless = re-schedulable.

IX. Disposability — maximize robustness with fast startup and graceful shutdown
  Startup: < 30 seconds (readiness probe must pass quickly)
  Shutdown: handle SIGTERM, drain in-flight requests, exit cleanly
  Why: Kubernetes reschedules pods. Fast start + graceful stop = safe rescheduling.

XI. Logs — treat logs as event streams
  Write to stdout/stderr only (no log files).
  Kubernetes collects stdout/stderr from each container.
  Log aggregator (Fluentd/Vector) ships to Elasticsearch/CloudWatch/Datadog.
  Why: applications don't own log rotation, storage, or shipping.
       Stdout is the universal contract.
```

---

## Step-by-Step Execution

### Designing a Production Deployment Pipeline from Scratch

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Requirements** — The list of what a design must achieve and the limits it must respect. Good design starts by writing them down (service type, team size, reliability target, legal constraints).

**Service / microservice** — A program that does one clear job (for example "take payments" or "manage orders") and that other programs call over a network. *(explained fully in "Prerequisites" above)*

**Go, Node.js, Python, Java** — Four popular programming languages. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**SLO / uptime / 99.9%** — A *Service Level Objective* is a measurable reliability target the team promises itself. *Uptime* is the share of time a service works. 99.9% uptime allows about 43 minutes of downtime per 30-day month (0.1% of 43,200 minutes); "three nines".

**PCI-DSS / compliance** — *Payment Card Industry Data Security Standard*: rules every company handling credit-card data must follow (encryption, access control, audit trails). *Compliance* means provably following such rules, and auditors check it.

**Latency / p99** — *Latency* is how long a request takes; *p99* is the time that 99% of requests beat (the slow tail); `ms` = milliseconds. *(explained fully in "Canary Deployment" above)*

**GitLab CI** — GitLab's built-in pipeline system, comparable to GitHub Actions, with strong security features.

**Self-hosted runners / vCPU / RAM / pricing** — *Hosted* runners are machines GitHub rents out per minute ($0.008/min for 2 vCPU, 7 GB RAM); *self-hosted* runners are bigger machines you provide yourself, much cheaper under heavy use. *(explained fully in "7. Pipeline Performance Optimization" above)*

**GitHub Actions** — GitHub's built-in automation service. *(explained fully in "The Complete Pipeline" above)*

**Lint / linter** — A tool that reads source code without running it and flags style problems and likely mistakes (unused variables, suspicious patterns). *(explained fully in "Learning Objectives" above)*

**Unit test** — A test of one small piece of code in isolation, such as a single function. *(explained fully in "Learning Objectives" above)*

**Code coverage / coverage gate** — The percentage of your code lines that are executed by at least one test. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**SAST (and semgrep, gosec, bandit)** — *Static Application Security Testing*: reading source code, without running it, to find insecure patterns (tools: semgrep, gosec, bandit). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Secret scan** — A check that searches code and commits for accidentally included passwords or keys (e.g. strings that look like an AWS key).

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**PostgreSQL (postgres) / Redis** — *PostgreSQL* is a popular open-source database; *Redis* is a very fast in-memory store used as a cache. `image: postgres:15` means "run the Postgres image, version tag 15". *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**trivy fs, snyk test, npm audit, --severity, --exit-code** — Commands that scan for known vulnerabilities (`trivy fs`, `snyk test`, `npm audit`); `--severity HIGH,CRITICAL` limits to serious ones and `--exit-code 1` makes findings fail the step. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Multi-arch (multi-architecture)** — An image built for more than one *CPU architecture*, meaning more than one family of processor design. *(explained fully in "The Complete Pipeline" above)*

**Cache / hit rate** — A stored copy of something expensive to produce so it can be reused. *(explained fully in "7. Pipeline Performance Optimization" above)*

**cosign / Sigstore / Rekor / keyless signing** — *cosign* digitally signs container images (project: Sigstore). *Rekor* is the public append-only log of signatures; *keyless* signing proves identity through the build job's OIDC token instead of a private key. Note: `COSIGN_EXPERIMENTAL` is no longer needed in cosign 2.x. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**SBOM (Software Bill of Materials)** — A complete ingredient list of a program: every library and component inside it, with versions. *(explained fully in "Learning Objectives" above)*

**ArgoCD** — A tool that runs inside Kubernetes, watches a Git repository, and makes the cluster match what Git describes. *(explained fully in "Learning Objectives" above)*

**Environment (dev / staging / production)** — A separate, complete copy of the system for a particular purpose. *(explained fully in "The Complete Pipeline" above)*

**Flagger** — A tool that automates canary releases on Kubernetes. *(explained fully in "The Complete Pipeline" above)*

**Error budget** — The amount of failure a reliability target allows. With a 99% success target, the budget is 1%; once it is used up, the team should slow down releases and fix reliability.

**Ramp steps (5%, 15%, 30%, 60%, 100%)** — The planned sequence of canary percentages. "4 increments x 1 min = 4 minutes minimum" means that if each step waits 1 minute for checks, the quickest possible rollout is about 4 minutes (`x` or `×` means multiplied by).

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**kubectl** — The command-line tool used to talk to a Kubernetes cluster ("kube control"). *(explained fully in "GitOps Flow" above)*

**Drift** — When the real system slowly stops matching what is written down, usually because someone changed it by hand. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Vault / AWS Secrets Manager** — Dedicated services for storing and handing out secrets (passwords, keys) securely, with access control and an audit log. *HashiCorp Vault* can be run yourself; *AWS Secrets Manager* is Amazon's. Programs fetch secrets from there at runtime, so nothing sensitive sits in Git.

**Admission webhook / policy enforcement** — Kubernetes lets an *admission webhook* inspect every new object just before it is created and accept or reject it. *(explained fully in "6. Supply Chain Security" above)*

**Audit log** — A tamper-resistant record of who did what and when. Here, ArgoCD's sync history serves as the deployment audit log.

**Branch protection / required reviewers** — A repository setting that forbids pushing straight to `main`. Changes must come through a pull request with a number of approving reviewers (here 2) and passing CI.

**Parallelism / wall time** — Running independent tasks at the same time instead of one after another. *(explained fully in "7. Pipeline Performance Optimization" above)*

</details>

```
Requirements:
  Service: payment-service (Go, Kubernetes)
  Team: 10 engineers, deploy multiple times per day
  SLO: 99.9% uptime, < 200ms p99 latency
  Constraint: PCI-DSS compliance (financial data)

Step 1: Choose CI platform
  GitHub Actions (if on GitHub): zero-infra, fast setup
  Self-hosted runners for: security-sensitive builds, expensive integration tests
  GitLab CI (if on GitLab): built-in, strong security features
  
Step 2: Design CI stages (ordered by fail-fast priority):
  Stage 1: Lint (30s) — catch syntax/style errors before running tests
  Stage 2: Unit tests + coverage gate 80% (2m)
  Stage 2: SAST / secret scan (parallel with unit tests, 2m)
  Stage 3: Integration tests with PostgreSQL + Redis (5m)
  Stage 3: Dependency scan (Trivy fs, parallel with integration tests, 2m)
  Stage 4: Build multi-arch Docker image (3m, with cache)
  Stage 4: Container scan (Trivy image, parallel with build if pre-built, 2m)
  Stage 5: Sign image (cosign, keyless) + generate SBOM (1m)
  
  Total pipeline time: ~14 minutes (parallelized appropriately)

Step 3: Choose CD platform
  ArgoCD: GitOps pull model, Kubernetes-native, strong RBAC
  
Step 4: Environment strategy
  dev → auto-deploy on main merge (no approval)
  staging → auto-deploy after dev is healthy for 15 minutes
  production → manual approval gate + Flagger progressive delivery

Step 5: Define deploy-gate metrics (Flagger):
  success_rate > 99% (error budget: 1%)
  latency_p99 < 200ms
  Analysis interval: 1 minute
  Steps: 5%, 15%, 30%, 60%, 100% (4 increments × 1 min = 4 minutes minimum)
  
Step 6: Rollback strategy
  Automated: Flagger rolls back if metrics breach
  Manual: git revert → PR → ArgoCD syncs
  Emergency: kubectl rollout undo (bypasses GitOps, creates drift)
             → reconcile drift: git revert reflects the rollback
  
Step 7: Compliance requirements (PCI-DSS):
  Image signing (cosign) → provenance for every deployed artifact
  SBOM generation → vulnerability tracking
  Approved image policy (Kyverno) → only signed images from approved repo run
  Audit log: ArgoCD sync history = deployment audit log (who, what, when)
  Secrets: stored in Vault or AWS Secrets Manager, never in git
  Branch protection: main branch requires 2 reviewers + CI passing
```

---

## Deep Dive

### Pipeline-as-Code vs GUI-Based Pipelines

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Jenkins** — An older, very widely used open-source automation server that you install and run yourself to build, test and deploy software. *(explained fully in "The Complete Pipeline" above)*

**GUI-based pipeline / Azure DevOps** — A pipeline built by clicking in a web interface (Jenkins' traditional style, Azure DevOps "classic"). The configuration lives inside the tool, not in your repository, so it is hard to review, copy or reproduce. *Azure DevOps* is Microsoft's development-services suite.

**Pipeline-as-code** — Writing the pipeline as a text file stored in the repository next to the code (`.github/workflows/*.yaml`; the `*` is a wildcard for any file name). It gets the same benefits as code: review, history, copying, rollback.

**"Works on my machine"** — A famous complaint: something runs fine on one computer but not another because environments differ. The cure is making environments reproducible.

**Reproducible** — Giving exactly the same result every time you repeat the process. *(explained fully in "Importance" above)*

**Tekton / Task / Pipeline / PipelineRun** — A pipeline system that runs on Kubernetes itself: each step is a container in a pod. Its building blocks are *Tasks*, *Pipelines* (a sequence of tasks) and *PipelineRuns* (one execution).

**CRD (Custom Resource Definition)** — A way to teach Kubernetes new kinds of objects (such as `Pipeline` or `Application`) beyond its built-in ones, using the same tools and permissions.

**RBAC (Role-Based Access Control)** — A permission system: people and programs get *roles* (reader, editor, admin), and each role allows specific actions. Kubernetes has this built in.

**Multi-tenant / isolation** — *Multi-tenant* means one shared system serves several separate teams (tenants). Isolation means one team's work cannot see or disturb another's.

**Argo Workflows / DAG** — A Kubernetes tool that runs jobs described as a *DAG*, a *Directed Acyclic Graph*: boxes (steps) with arrows ("run after") and no loops. It can run many branches in parallel and decide steps conditionally. Used for complex pipelines, machine-learning training and batch jobs (large offline jobs).

**GitHub Actions** — GitHub's built-in automation service. *(explained fully in "The Complete Pipeline" above)*

**GitLab CI** — GitLab's built-in pipeline system, comparable to GitHub Actions, with strong security features. *(explained fully in "Designing a Production Deployment Pipeline from Scratch" above)*

**Trade-off** — A situation where improving one thing costs you another. *(explained fully in "Learning Objectives" above)*

</details>

```
GUI-based pipelines (Jenkins traditional, Azure DevOps classic):
  Pipeline defined via web UI
  ❌ Not version-controlled → pipeline changes not audited
  ❌ Not reproducible → "works on Jenkins, not on my machine"
  ❌ Not portable → tied to specific Jenkins instance config
  ❌ Drift between environments: staging pipeline ≠ production pipeline

Pipeline-as-code (GitHub Actions, GitLab CI, Tekton, Argo Workflows):
  Pipeline defined in .github/workflows/*.yaml (in the application repo)
  ✅ Version-controlled: pipeline changes go through PR review
  ✅ Reproducible: YAML defines exact steps, containers, environment
  ✅ Portable: move repos = move pipeline
  ✅ Consistent: same pipeline runs on PR, main branch, release

Tekton (Kubernetes-native pipeline):
  Runs CI tasks as Kubernetes pods (each step is a container)
  Tasks, Pipelines, PipelineRuns defined as CRDs
  Advantage: true isolation (each step in its own pod), native Kubernetes RBAC
  Disadvantage: much more verbose than GitHub Actions YAML
  Use when: need Kubernetes-level security isolation between CI steps,
             or: multi-tenant CI where teams run pipelines in shared cluster

Argo Workflows (Kubernetes-native DAG workflows):
  Defines CI/CD as a DAG (directed acyclic graph) of steps
  More expressive than GitHub Actions (true parallel DAG, conditional branching)
  Use when: complex pipeline topologies, ML training pipelines, batch pipelines
```

### Secrets Management in CI/CD

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Secret** — Any sensitive value that must stay private: passwords, API keys (codes that let a program use a service), certificates, tokens.

**API key / TLS certificate / registry credential** — An *API key* is a password-like code a program uses to call another service. A *TLS certificate* is a digital ID that lets a server prove its identity and encrypt traffic (the padlock in a browser). *Registry credentials* are the login for the image registry.

**Credentials / blast radius** — *Credentials* are secrets (passwords, keys, tokens) that prove who you are. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Vault / AWS Secrets Manager** — Dedicated services for storing and handing out secrets (passwords, keys) securely, with access control and an audit log. *(explained fully in "Designing a Production Deployment Pipeline from Scratch" above)*

**OIDC / permissions** — *OIDC* lets one system prove its identity to another with a short-lived signed token instead of a stored password; `permissions:` limits what a job may do (least privilege). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Workload identity / STS / AssumeRoleWithWebIdentity / IAM role** — Letting a program prove who it is through a short-lived token instead of a stored password. In AWS, *IAM* (Identity and Access Management) defines *roles* (sets of permissions). *STS* (Security Token Service) hands out temporary credentials; the call `AssumeRoleWithWebIdentity` swaps the GitHub OIDC token for them. A role is named by an *ARN* (Amazon Resource Name), like `arn:aws:iam::123456789:role/GitHubActionsRole`.

**aws secretsmanager get-secret-value / region** — A command that fetches a secret by name (`--secret-id prod/payment/db-password`). `aws-region: us-east-1` is the data-centre region (northern Virginia) to talk to. The role's policy `secretsmanager:GetSecretValue` allows reading only chosen secrets (least privilege).

**GitHub Secrets / encryption at rest / AES-256 / masking** — GitHub's built-in encrypted store for secrets, used in workflows as `${{ secrets.DB_PASSWORD }}`. *Encrypted at rest* means scrambled while stored; *AES-256* is a strong encryption standard. *Masked* means any occurrence in logs is replaced with `***`. Limit: they are static, so they must be rotated by hand. *Rotation* means periodically changing a secret.

**Base64 (encoding vs encryption)** — A way to write any data using only letters and digits. It is *not* encryption: anyone can decode it instantly. A Kubernetes Secret in Git is merely base64, so effectively plain text.

**Git** — The most popular tool for tracking changes to code. *(explained fully in "Learning Objectives" above)*

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**Sealed Secrets / kubeseal** — A tool that encrypts a secret with the cluster's public key (`kubeseal --cert ... < secret.yaml > sealed-secret.yaml`; `<` feeds a file in, `>` writes the result out) so that only the controller inside the cluster, holding the private key, can decrypt it. The encrypted file is safe to commit.

**Private / public key** — Two linked secrets used in signing. *(explained fully in "6. Supply Chain Security" above)*

**External Secrets Operator** — A Kubernetes add-on that fetches the secret from Vault or AWS at runtime and creates the Kubernetes Secret itself, so no encrypted copy lives in Git. An *operator* is a program that manages a kind of application inside Kubernetes.

**CRD (Custom Resource Definition)** — A way to teach Kubernetes new kinds of objects (such as `Pipeline` or `Application`) beyond its built-in ones, using the same tools and permissions. *(explained fully in "Pipeline-as-Code vs GUI-Based Pipelines" above)*

</details>

```
Where secrets live in a CI/CD pipeline:
  CI secrets: API keys, registry credentials, deployment credentials
  CD secrets: database passwords, service API keys, TLS certificates
  
Secrets hierarchy (most to least secure):
  
Level 1: Vault / AWS Secrets Manager (recommended):
  Secrets stored externally, never in git
  CI: requests secret at runtime using OIDC token (workload identity)
    - GitHub Actions: OIDC token → AWS STS AssumeRoleWithWebIdentity → get secret
    - No static credentials in CI → cannot be leaked via repo exposure
  
  GitHub Actions OIDC → AWS Secrets Manager:
    - uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: arn:aws:iam::123456789:role/GitHubActionsRole
        aws-region: us-east-1
    # Role policy: secretsmanager:GetSecretValue for specific secrets only
    - name: Get DB password
      run: aws secretsmanager get-secret-value --secret-id prod/payment/db-password

Level 2: GitHub/GitLab encrypted secrets:
  Secrets stored in GitHub Secrets (AES-256 encrypted at rest)
  Referenced in workflow: ${{ secrets.DB_PASSWORD }}
  Masked in logs: GitHub replaces secret values with ***
  Limitation: static secrets (rotated manually)

Level 3: Sealed Secrets (for GitOps):
  Problem: how to store Kubernetes Secrets in git?
  git + kubernetes Secret = base64-encoded plaintext in your repo (NOT encrypted)
  
  Sealed Secrets solution:
    SealedSecret controller in cluster has a private key (never leaves cluster)
    Engineer: kubeseal --cert <cluster-public-key> < secret.yaml > sealed-secret.yaml
    Sealed secret: encrypted with cluster public key → safe to commit to git
    In cluster: SealedSecret controller decrypts → creates Kubernetes Secret
    
  Alternative: External Secrets Operator (pulls from Vault/AWS SM at runtime)
    ExternalSecret CRD: "fetch this secret from AWS SM and create a K8s Secret"
    Advantage: no sealed secret in git, secrets always fresh from source
```

### Deployment Frequency as a Technical Metric

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**DORA metrics** — *DevOps Research and Assessment* is a long-running research programme (now part of Google) that found four numbers predict how well a software team delivers. *DevOps* is the culture and practice of developers and operations working together. Elite, High, Medium and Low are performance bands. *Note:* DORA's reports have since renamed the fourth metric "failed deployment recovery time" and added a fifth (rework rate); the chapter's four are the classic set.

**Deployment frequency** — How often a team releases to production. Elite teams deploy many times a day.

**Lead time for changes** — The time from a developer finishing a change (the commit) to it running in production. Elite: under one hour.

**Change failure rate** — The share of deployments that cause an incident or need a fix or rollback. 0-15% is elite.

**MTTR (Mean Time To Restore)** — The average time to get service working again after a failure. "Mean" is the ordinary average.
- *Example:* incidents lasting 10, 20 and 30 minutes give an MTTR of 20 minutes.

**Incident** — An unplanned problem in a live system that affects users, such as a website being down or payments failing. *(explained fully in "Importance" above)*

**Metric** — A number measured over time that describes how a system is doing, for example requests per second, how many requests failed, or how much memory is used. *(explained fully in "Prerequisites" above)*

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

</details>

DORA (DevOps Research and Assessment) metrics define four key metrics for software delivery performance:

```
1. Deployment Frequency
   Elite: multiple times per day (per service)
   High: once per day to once per week
   Medium: once per week to once per month
   Low: once per month or less

2. Lead Time for Changes
   Elite: < 1 hour (commit → production)
   High: 1 day to 1 week
   Medium: 1 week to 1 month
   Low: 1-6 months

3. Change Failure Rate
   Elite: 0-15% of deployments cause incidents
   High: 16-30%
   Low/Medium: 46-60%

4. Time to Restore Service (MTTR)
   Elite: < 1 hour
   High: < 1 day
   Medium: 1 day to 1 week
   Low: 1 week to 1 month

CI/CD impact on DORA metrics:
  Deployment frequency: CI removes manual testing gates → deploys multiple times/day
  Lead time: automated pipeline: commit → production in minutes (not days)
  Change failure rate: canary + automated rollback → fewer incidents reach full exposure
  MTTR: git revert + ArgoCD sync: rollback in < 3 minutes (not 4 hours)
```

---

## Real-World Example

### Google's Borg Deployment System — The Origin of Continuous Deployment

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Borg** — Google's internal cluster manager that decides which of its many servers runs each program. It inspired Kubernetes. *Note:* Borg schedules programs; the deployment automation described here is a separate set of Google tools, loosely called by this section's title.

**Continuous Deployment (CD)** — Like continuous delivery, but with no human button: every change that passes all checks goes to production automatically. *(explained fully in "Learning Objectives" above)*

**Test / automated test** — A small program that checks another program behaves correctly, and reports pass or fail. *(explained fully in "Importance" above)*

**Blaze / Bazel** — *Blaze* is Google's internal build tool; the public open-source version is *Bazel* (see section 7). It enforces tests and reproducible builds.

**Hermetic build** — A build that depends on nothing but declared, fixed inputs (no "whatever happened to be installed on the machine"), and has no internet surprises. *(explained fully in "6. Supply Chain Security" above)*

**Reproducible** — Giving exactly the same result every time you repeat the process. *(explained fully in "Importance" above)*

**Binary authorization** — A rule that production only runs programs ("binaries") that were built by the official build system and passed required tests, proven by signature. Engineers cannot just copy a file onto a server.

**Digital signature / signed image** — A piece of data, created with a secret key, that proves who made something and that it has not been changed since. *(explained fully in "Learning Objectives" above)*

**Canary tier / first-class operation** — A small group of instances running the new version first. Calling rollback a *first-class operation* means it is a routine, well-built feature of the system, not an emergency hack. "Roll back first, fix second" is the guiding rule.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**Cache / hit rate** — A stored copy of something expensive to produce so it can be reused. *(explained fully in "7. Pipeline Performance Optimization" above)*

</details>

Google deploys updates to its services thousands of times per day. This is only possible because of:

1. **Mandatory automated tests.** All code at Google goes through Blaze (internal Bazel) testing before being allowed to submit. Test coverage requirements are enforced by the build system — not by culture.

2. **Hermetic builds.** Every build at Google is hermetic (all dependencies are versioned, builds are reproducible). The same commit built twice produces the same binary. This enables: "rollback to commit X" to always produce the same artifact.

3. **Binary authorization.** Google's production clusters (Borg) only accept binaries that have passed specific test suites and been signed by the build system. Engineers cannot deploy an unsigned binary.

4. **Canary infrastructure.** Every service has a "canary" tier: a small number of instances running the new version. Traffic is gradually shifted. Automated analysis gates the rollout.

5. **Rollback as a first-class operation.** Rollback at Google takes seconds (the old binary is cached in the build system and deployment framework). The expectation is: if something goes wrong, you roll back first, fix second.

This infrastructure is what allows 20,000+ engineers to deploy code to shared production services simultaneously without constant conflicts and incidents.

---

## Failure Scenarios

### Scenario 1: Secret Leaked via Git History

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Secret** — Any sensitive value that must stay private: passwords, API keys (codes that let a program use a service), certificates, tokens. *(explained fully in "Secrets Management in CI/CD" above)*

**Log / logging** — Text lines a program writes describing what it did and what went wrong, kept for debugging. Logs often get copied to many tools and people, so secrets in them spread widely.

**log.Printf / log.WithField / %s** — Go code. `log.Printf("DB URL: %s", dbURL)` writes a line to the log, where `%s` is a placeholder replaced by the value of `dbURL`. That is the mistake: it prints a password. `log.WithField("dbHost", host).Info(...)` is *structured logging*: records named fields (here only the host) instead of whole strings.

**Connection string** — A short piece of text that tells a program how to reach a database or other service: the address, port, user name and often the password. *(explained fully in "Why This Matters" above)*

**Git history** — Git keeps every past version forever, so a password committed once stays retrievable even after the file is edited. That is why leaked secrets in Git must be rotated, not just deleted.

**Rotate credentials** — Replace a password or key with a new one so that any copy that leaked becomes useless.

**Kubernetes (K8s)** — A very popular open-source system that runs and manages containers across a cluster of computers. *(explained fully in "Prerequisites" above)*

**Rolling restart** — Restarting pods a few at a time (not all at once) so that they pick up new settings without downtime.

**Audit / auditable** — To audit is to look back and check exactly what happened, who did it and when. *(explained fully in "Importance" above)*

**Secret scanners: git-secrets, detect-secrets, trufflehog, GitHub secret scanning** — Tools that look for strings that match patterns of passwords and keys. *git-secrets*, *detect-secrets* and *trufflehog* run on your code and history; GitHub Advanced Security's secret scanning watches commits, pull requests and issues and alerts at once.

**Pull request (PR) / merge** — A request on GitHub/GitLab asking teammates to review your changes and *merge* them (combine them) into the main code. *(explained fully in "The Complete Pipeline" above)*

**Configuration (config) / misconfiguration** — *Configuration* is the set of settings a program reads when it starts, such as which database to connect to, how many workers to use, or which feature to enable. *(explained fully in "Why This Matters" above)*

</details>

```
Engineer adds a debugging print statement: log.Printf("DB URL: %s", dbURL)
Code reviewed, merged to main. CI passes.
Pipeline deploys to production.

Security team: scans GitHub CI logs → finds DB URL with credentials in plain text.
  DB URL: postgresql://admin:SuperSecret123@prod.db.internal:5432/payments

Response:
  1. Rotate DB credentials immediately (generate new password)
  2. Update Kubernetes Secret with new credentials
  3. Rolling restart payment-service (picks up new credentials)
  4. Audit: who/what accessed the DB URL? Check DB logs for unusual connections.
  5. Scan git history: was the credential committed? (It wasn't — only in logs)
  6. Remediation: remove the log statement, re-deploy

Prevention:
  1. Secrets scanning in CI: git-secrets, detect-secrets, trufflehog
     Runs on every commit: scans for patterns matching credentials
     Blocks PR merge if credential pattern found
  
  2. Never log configuration values (especially connection strings)
     Structured logging: log field names, not values:
     log.WithField("dbHost", host).Info("connecting to database")
     (Host only, not the full URL with password)
  
  3. GitHub Advanced Security: secret scanning (scans all commits, PRs, issues)
     Alerts immediately if a secret pattern is pushed
  
  4. Environment-specific secrets: DB URL never hardcoded, always from environment
     Zero chance of leaking: if the code never has the secret, it can't leak it
```

### Scenario 2: Bad Deploy Cascades Before Automated Rollback

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Flagger** — A tool that automates canary releases on Kubernetes. *(explained fully in "The Complete Pipeline" above)*

**Error rate** — The share of requests that fail, as a percentage. *(explained fully in "The Complete Pipeline" above)*

**Memory leak** — A program keeps asking for memory (RAM, the short-term working storage of a computer) and never gives it back, so usage grows until it runs out.
- *Analogy:* a bath with the tap on and the plug in: sooner or later it overflows.

**OOM / OOMKilled / memory limit** — *Out Of Memory*. Kubernetes gives each pod a memory limit (here 2 GB, gigabytes). A pod that exceeds it is killed (status *OOMKilled*) and restarted; a restart resets the leak, so the problem looks intermittent.

**MB, GB, Mi** — MB = megabytes (about a million bytes), GB = gigabytes (a thousand MB). `1500Mi` is Kubernetes' way of writing 1,500 mebibytes (a mebibyte is 1,048,576 bytes), approximately 1.5 GB.

**T=0, T=5m timelines** — `T=` marks time since the canary went live (m = minutes). Each line says what happened at that moment.

**Automated rollback** — A rollback that software performs by itself the moment it detects bad numbers, with no human needed. *(explained fully in "Learning Objectives" above)*

**Flagger config keys: canaryWeight, stepWeight, threshold, interval, analysis, thresholdRange** — Flagger settings: `stepWeight` (increase per step), `interval` (how often to check), and `analysis.metrics` with `thresholdRange` min/max. (Chapter's `canaryWeight`/`threshold` meanings are simplified.) *(explained fully in "Canary Deployment" above)*

**Resource metrics as canary gates** — Error rate and latency are *lagging* signals; they move only after users are hurt. Memory use rises first, so it is a *leading* signal that gives earlier warning.

</details>

```
Payment service: new version deployed. Canary at 5% (Flagger).
Configuration: analysis interval=5m, threshold=error_rate<1%.

At T=0: canary goes live. 5% of traffic to v2.
At T=1m: v2 has a memory leak. Memory grows 100 MB/minute.
At T=5m: first Flagger analysis. Memory hasn't caused OOM yet (500 MB used).
         Error rate: 0.1% (within threshold). Flagger: advance to 15%.
At T=10m: 15% canary. Memory: 1.5 GB (approaching limit of 2 GB).
          Some pods approaching OOM. Error rate: 0.8% (still within 1% threshold).
          Flagger: advance to 30%.
At T=11m: pods OOMKilled. New pods started (memory leak resets).
          Error rate briefly spikes to 8% during pod restart.
At T=12m: Flagger detects error_rate > 1% threshold → rollback triggered.
          v2 weight → 0%. v1 gets 100% traffic.

Impact: 12 minutes of degraded service (15-30% of users on v2 experienced OOM errors).

Better analysis configuration:
  Add memory metric to Flagger analysis:
    - name: memory-usage
      thresholdRange:
        max: 1500Mi   # max 1.5 GB before rollback
      interval: 2m
  
  With memory metric:
    At T=4m (first analysis with memory metric):
    memory usage: 400 MB → OK
    At T=6m: memory: 600 MB → OK
    At T=8m: memory: 800 MB → OK
    At T=10m: memory: 1000 MB → OK (still < 1500 MB limit)
    At T=12m: memory: 1200 MB → OK
    At T=14m: memory: 1400 MB → OK
    At T=16m: memory: 1500 MB → BREACH → rollback triggered
    
  With shorter interval (1m) and tighter memory threshold:
    At T=8m: memory: 800 MB → with 500 MB threshold: rollback at T=6m
    
  Lesson: canary metrics must include resource utilization, not just error rate and latency.
  Memory leaks don't always manifest as errors immediately.
```

---

## Performance Considerations

### Build Time Optimization — Real Numbers

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Baseline / incremental compile** — A *baseline* is a measurement before any improvement. An *incremental* build recompiles only what changed, rather than everything.

**Go, Node.js, Python, Java** — Four popular programming languages. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**go.mod / go.sum / go mod download** — `go.mod` lists the libraries a Go program needs; `go.sum` stores their checksums (fingerprints to detect tampering). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**go build, CGO_ENABLED=0, -ldflags="-s -w"** — `go build -o name ./cmd/server` compiles the program; `CGO_ENABLED=0` makes it self-contained and `-ldflags="-s -w"` strips debug symbols to shrink it. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Dockerfile** — A text recipe for building an image: `FROM` (base), `WORKDIR`, `COPY`, `RUN`, `USER`, `EXPOSE`, `ENTRYPOINT`. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Layer / layer cache** — Each Dockerfile instruction produces a *layer*. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Cache / hit rate** — A stored copy of something expensive to produce so it can be reused. *(explained fully in "7. Pipeline Performance Optimization" above)*

**actions/cache / S3 / restore speed** — A GitHub Actions feature that saves and restores folders (like downloaded libraries) between runs. *(explained fully in "7. Pipeline Performance Optimization" above)*

**Cache key / hashFiles / restore-keys / runner.os** — In `actions/cache`, `path` lists folders to save (`~/go/pkg/mod` is where Go stores downloaded libraries; `~` means the home folder). `key` identifies the entry: `hashFiles('go.sum')` computes a fingerprint of that file, so the key changes only when dependencies change. `restore-keys` are fallback prefixes used when the exact key is missing, giving a partly useful cache. `runner.os` is the operating system (Linux). The `|` introduces a multi-line list.

**Speed-up factor (6x)** — "6× faster" means the new time is one sixth of the old one: 90 seconds down to 15.

</details>

```
Baseline Go service: 5,000 lines of code, 50 dependencies

Without optimization:
  go mod download: 45 seconds (downloading 50 deps, no cache)
  go build: 30 seconds (full compile)
  docker build: 15 seconds (new layer every time)
  Total: ~90 seconds per run

With caching:
  go mod download: 2 seconds (cache hit, only downloads changed deps)
  go build: 10 seconds (incremental, only recompiles changed packages)
  docker build: 3 seconds (layer cache hit for deps layer)
  Total: ~15 seconds per run (6× faster)

GitHub Actions cache strategy:
  - uses: actions/cache@v3
    with:
      path: |
        ~/go/pkg/mod
        ~/.cache/go-build
      key: go-${{ runner.os }}-${{ hashFiles('go.sum') }}
      restore-keys: go-${{ runner.os }}-
  # key includes go.sum hash: cache invalidated only when deps change
  # restore-keys: fallback to any previous go cache if exact match misses
```

---

## Trade-offs

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trade-off** — A situation where improving one thing costs you another. *(explained fully in "Learning Objectives" above)*

**Markdown table** — A grid written with `|` characters. The first row names the columns, the next row of dashes separates headers from data, and each further row is one option being compared.

**Blue-green deployment** — Running two full copies of production: "blue" (current) and "green" (new). *(explained fully in "Learning Objectives" above)*

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Feature flag** — An on/off switch inside the code that decides whether a feature is active. *(explained fully in "Learning Objectives" above)*

**Rolling update** — A way of releasing a new version by replacing old pods with new ones a few at a time, so the service never fully stops. *(explained fully in "Prerequisites" above)*

**Blast radius (of a release)** — How many users or systems are hurt if this particular release is bad. All-or-nothing = everyone at once; progressive = only the exposed percentage; a feature flag can limit it to a chosen group.

**Infrastructure cost / compute** — *Compute* means processing power you pay for (servers, CPU time). *2× compute* means you pay twice as much while both copies run; *+N% canary pods* means the canary adds only a small extra.

**DB migration complexity** — How hard it is to change a database design while two program versions run side by side. Blue-green needs schema compatibility because instant rollback must still work against the new schema; gradual canary releases expose problems earlier and smaller.

**Rolling update (comparison row)** — The default Kubernetes strategy: pods are swapped a few at a time, needing no extra machines, with undo taking about 3 minutes.

**Pull vs push model** — In a *push* model an outside system (the CI pipeline) pushes changes into the cluster, so it needs powerful keys to the cluster. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Ephemeral cluster per PR** — Giving every pull request its own temporary full cluster rather than only a namespace. This is the strongest isolation and best security, but the most work and cost.

**Hermetic builds (Bazel) in the comparison** — Fastest when cached and most reproducible, but very complex to adopt, hence "Very high" complexity.

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

</details>

| Strategy | Rollback Speed | Blast Radius | Infrastructure Cost | DB Migration Complexity |
|----------|----------------|--------------|---------------------|------------------------|
| Blue-Green | Instant (~5s) | All-or-nothing | 2× compute | High (schema compat needed) |
| Canary | Immediate (Flagger) | 1-100% progressive | +N% canary pods | Low (gradual, observable) |
| Feature Flag | < 30s | Per-flag granularity | Minimal (flag eval overhead) | Low (code never changes) |
| Rolling Update | ~3 min (undo) | Progressive | None (same replicas) | Medium |

| Pipeline Approach | Speed | Security | Complexity |
|------------------|-------|----------|------------|
| Push to cluster (kubectl) | Fast | Poor (broad credentials) | Low |
| GitOps (ArgoCD pull) | +3 min (git sync) | Good (limited CI creds) | Medium |
| Ephemeral cluster per PR | Highest isolation | Best | High |
| Hermetic builds (Bazel) | Cached: very fast | Best (reproducible) | Very high |

---

## Production Considerations

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Pinning to a SHA / mutable tag** — *Pinning* means referring to an exact immutable version. A tag like `v4` is movable: its owner can change what it points to. A full SHA (`b4ffde65...`) cannot be moved, so malicious updates cannot sneak in.

**Malicious update to an action** — Third-party actions run inside your pipeline with access to its secrets; if an attacker takes over an action and moves its tag, every pipeline that trusts the tag runs their code.

**Secret** — Any sensitive value that must stay private: passwords, API keys (codes that let a program use a service), certificates, tokens. *(explained fully in "Secrets Management in CI/CD" above)*

**Symmetric vs asymmetric encryption / break-glass** — *Symmetric* encryption uses one shared key to lock and unlock, so the key must be shared and guarded everywhere. *Asymmetric* uses a public key to lock and a private key to unlock (see private/public key). *Break-glass* means an emergency procedure for bypassing normal controls (like smashing the glass on a fire alarm), which is risky if it depends on shared keys.

**Sealed Secrets / kubeseal** — A tool that encrypts a Kubernetes secret with the cluster's public key so the encrypted file is safe to commit to Git; only the controller inside the cluster can decrypt it. *(explained fully in "Secrets Management in CI/CD" above)*

**External Secrets Operator** — A Kubernetes add-on that fetches the secret from Vault or AWS at runtime and creates the Kubernetes Secret itself, so no encrypted copy lives in Git. *(explained fully in "Secrets Management in CI/CD" above)*

**Build-time budget** — A rule that CI must finish in a stated time (here under 15 minutes). Adding slower tests means offsetting savings elsewhere.

**Admission webhooks for signed images** — See the supply chain section: a cluster rule that refuses unsigned images, even if an administrator runs `kubectl apply` by hand.

**Rollback drill** — A scheduled practice in which the team deliberately rolls back in production-like conditions to prove it works and is fast. Like a fire drill.

**Separating code and manifests repos** — Application code and deployment files change at different speeds and need different reviewers, so they live in different repositories. CI changes the code repo; CD watches the manifests repo.

</details>

1. **Pin all CI action versions and container images to a SHA, not a tag.** `uses: actions/checkout@v4` can change behavior if v4 is updated. Use: `uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11` (SHA-pinned). A malicious update to a GitHub Action can compromise every pipeline that uses it.
2. **Never store secrets in git, even encrypted with symmetric keys.** Symmetric key management is complex and break-glass scenarios are risky. Use asymmetric Sealed Secrets or External Secrets Operator (pulls from Vault/AWS SM at runtime).
3. **Measure and gate on build times.** A CI pipeline that grows to 45 minutes is a productivity drain. Set a budget: CI must complete in < 15 minutes. When a new test suite is added, the engineer must also optimize something to keep within budget.
4. **Require signed images in production via admission webhooks.** An unsigned image should never run in production. Kyverno or OPA Gatekeeper enforce this at the cluster level — no exception, regardless of who kubectl-applies it.
5. **Test your rollback procedure regularly.** "We can roll back in 2 minutes" is only true if you've actually done it recently. Schedule quarterly rollback drills. An untested rollback that fails during an incident is worse than no rollback plan.
6. **Separate the k8s-manifests repo from the application code repo.** This enforces: CI changes code, CD deploys manifests. The two concerns have different review requirements, different change frequency, and different access control requirements.

---

## Common Beginner Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Container image** — A read-only package (a template) from which containers are started. *(explained fully in "Learning Objectives" above)*

**Environment (dev / staging / production)** — A separate, complete copy of the system for a particular purpose. *(explained fully in "The Complete Pipeline" above)*

**Non-deterministic build** — A build whose output can differ between runs (it may embed the time of the build, or pick the newest library available that day). Two builds of the same code are then not truly identical, which is why you build once and promote.

**SHA / commit hash / git SHA** — A long, unique code made from a commit's contents, such as `a1b2c3d4e5...`. *(explained fully in "The Complete Pipeline" above)*

**.env file / .env.example** — A text file of `NAME=value` settings loaded as environment variables. If a real `.env` with passwords is committed to Git, anyone who sees the repository sees the passwords. A `.env.example` with fake placeholder values documents which settings exist.

**Open-source repository** — A project whose code is public, so a leaked credential there is visible to the whole world (and automatic bots scan for them within seconds).

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses. *(explained fully in "Learning Objectives" above)*

**Trivy** — A free tool (by Aqua Security) that scans code folders, libraries and container images for known vulnerabilities. *(explained fully in "The Complete Pipeline" above)*

**Log4Shell / log4j** — *log4j* is a very widely used Java logging library. *(explained fully in "6. Supply Chain Security" above)*

**CVE / critical CVE** — A *CVE* (Common Vulnerabilities and Exposures) is a public ID for a known security hole in software, such as CVE-2021-44228 (Log4Shell). Each is rated by severity: low, medium, high or critical. A critical one in a library you use can let attackers take over your servers.

**Mutable tag (latest)** — A tag that can be re-pointed to another image later, so `payment-service:latest` today and tomorrow may be different programs. Two pods started a day apart could run different code. An immutable tag such as the git SHA never changes meaning.

**Tag (image tag)** — A short label attached to a version of an image so you can refer to it, like `payment:1.4` or `payment:sha-a1b2c3d`. *(explained fully in "The Complete Pipeline" above)*

</details>

1. **Rebuilding the Docker image per environment.** "Build in dev, rebuild in staging, rebuild in prod." Each build can have different behavior (non-deterministic build timestamps, library resolution, etc.). Build once, promote the same immutable artifact (identified by git SHA tag) across environments.
2. **Putting all secrets in environment variables via `.env` files committed to git.** `.env` files are the #1 source of credential leaks in open-source repositories. Use `.env.example` (with placeholder values) in git; never `.env` with real values.
3. **Not running security scans in CI because "they slow down the pipeline."** A 2-minute Trivy scan that catches a critical CVE (Log4Shell in a dependency) prevents a production compromise. Security scans are not optional; they are a pipeline stage with a budget.
4. **Using `latest` as the Docker image tag in deployments.** `latest` is mutable — it changes meaning on every push. Two pods with `image: payment-service:latest` may be running different code. Use immutable tags (git SHA: `payment-service:a1b2c3d`).

---

## Common Senior Engineer Mistakes

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**ArgoCD** — A tool that runs inside Kubernetes, watches a Git repository, and makes the cluster match what Git describes. *(explained fully in "Learning Objectives" above)*

**Drift** — When the real system slowly stops matching what is written down, usually because someone changed it by hand. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**syncPolicy: automated, prune, selfHeal, allowEmpty** — Rules for syncing. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Branch protection / required reviewers** — A repository setting that forbids pushing straight to `main`. *(explained fully in "Designing a Production Deployment Pipeline from Scratch" above)*

**Business-level metrics** — Numbers about whether the product's real purpose is being achieved (payments succeeded), as opposed to technical ones such as HTTP success. A request can technically succeed (HTTP status 200) while the body says "payment failed", so technical metrics look fine.

**HTTP status codes / success response** — The number a web server returns with each reply: 2xx success, 4xx the caller made a mistake, 5xx the server failed. Some systems return 200 even for failures and put the real error in the reply body.

**Third-party API** — A service run by another company that your program calls (a card processor, an email sender). It can be slow or down without your own code being at fault.

**Error rate** — The share of requests that fail, as a percentage. *(explained fully in "The Complete Pipeline" above)*

**Latency / p99** — *Latency* is how long a request takes; *p99* is the time that 99% of requests beat (the slow tail); `ms` = milliseconds. *(explained fully in "Canary Deployment" above)*

**Backward compatibility (v1 and v2 side by side)** — During a canary two versions run at once and use the same database. Each must work with the data written by the other, which the expand-contract migration pattern guarantees.

**Expand-contract pattern** — A safe way to change a database in two phases. *(explained fully in "Blue-Green Deployment" above)*

**Database schema / schema change** — The schema is the design of a database: which tables exist and which columns each has. *(explained fully in "Blue-Green Deployment" above)*

**Hotfix / broken main pipeline** — A *hotfix* is an urgent, small fix released outside the normal schedule. If the main branch's pipeline is broken, no hotfix can ship, so a broken pipeline is treated like an incident and the on-call engineer is *paged* (alerted by phone).

**On-call** — A rota in which an engineer must be reachable (often by phone alarm, even at 2 AM) to respond if the live system breaks. *(explained fully in "Why This Matters" above)*

**Incident** — An unplanned problem in a live system that affects users, such as a website being down or payments failing. *(explained fully in "Importance" above)*

</details>

1. **GitOps with ArgoCD `selfHeal: true` but no branch protection on the manifests repo.** selfHeal reverts manual kubectl changes. But if an engineer directly commits to the manifests repo's main branch without a PR: ArgoCD deploys it automatically, without review. Branch protection + required PR review on the manifests repo is essential.
2. **Canary deployment without adding new metrics per release.** Flagger measures: error rate, latency. But the new version adds a new feature that queries a third-party API. If the third-party API is slow, error rate looks fine (errors are returned as successful responses with error codes in the body). Add business-level metrics to Flagger analysis: `payment_success_rate`, not just `http_success_rate`.
3. **Progressive delivery without a database migration plan.** v1 and v2 run simultaneously during canary. If v2 requires a new DB column, and v1 writes records without that column: v2 may fail on records written by v1. Always use the expand-contract migration pattern (Chapter 12) so both v1 and v2 can read and write the schema simultaneously.
4. **Treating CI pipeline failures as blocking but non-urgent.** A broken main branch CI pipeline means: no new deployments to production. A broken pipeline that stays broken for 3 hours = 3 hours of no ability to ship hotfixes. Treat a broken main-branch pipeline like an incident. Page the on-call. Fix immediately.

---

## Architecture Smells

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture smell** — A warning sign in a design that does not prove a fault but suggests deeper trouble, like the smell of smoke. Each item lists the symptom, then the arrow gives the consequence.

**Manual deployment via SSH** — Logging into servers and typing commands by hand: no record, no repeatability, no automatic undo.

**Audit / auditable** — To audit is to look back and check exactly what happened, who did it and when. *(explained fully in "Importance" above)*

**Reproducible** — Giving exactly the same result every time you repeat the process. *(explained fully in "Importance" above)*

**Hermetic build** — A build that depends on nothing but declared, fixed inputs (no "whatever happened to be installed on the machine"), and has no internet surprises. *(explained fully in "6. Supply Chain Security" above)*

**Single monolithic CI job** — One huge serial job that does everything in a row: slow, hard to rerun parts of, and wasteful (the opposite of parallel stages).

**Context-switch / flow** — *Flow* is the focused state in which a person is productive. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Mutable tag (latest)** — A tag that can be re-pointed to another image later, so `payment-service:latest` today and tomorrow may be different programs. *(explained fully in "Common Beginner Mistakes" above)*

**Base64-encoded secrets ("illusion of security")** — Because base64 is trivially reversible, it looks scrambled but protects nothing.

**No staging environment** — Every change goes straight from review to production, so real users find the bugs.

**Staging environment** — A practice copy of production where a new version is tried out with test data before real users get it. *(explained fully in "Intuition" above)*

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Metric** — A number measured over time that describes how a system is doing, for example requests per second, how many requests failed, or how much memory is used. *(explained fully in "Prerequisites" above)*

**Long MTTR / no automated rollback** — If humans must be woken to roll back, recovery takes 30+ minutes, where an automated system takes under one.

**Automated rollback** — A rollback that software performs by itself the moment it detects bad numbers, with no human needed. *(explained fully in "Learning Objectives" above)*

**MTTR (Mean Time To Restore)** — The average time to get service working again after a failure. *(explained fully in "Deployment Frequency as a Technical Metric" above)*

</details>

- **Manual deployments via SSH and scripts** → no audit trail, no reproducibility, no rollback
- **"Works on my machine" — builds not hermetic** → CI might pass but production build differs
- **Single monolithic CI job** (everything serial) → 45-minute pipeline → developer flow destroyed
- **Image tag = `latest`** → deployments are not reproducible, rollback is undefined
- **Secrets in git** (even base64-encoded) → the illusion of security
- **No staging environment** → every change goes directly from code review to production
- **Canary with only error rate and latency** → memory leaks, business metric regressions go undetected
- **No automated rollback** → incidents require waking engineers, 30+ minute MTTRs

---

## Principal Engineer Perspective

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Platform team / internal customers / SLA** — A *platform team* builds shared tools for other engineers, who are its *internal customers*. An *SLA* (Service Level Agreement) is a promise about service quality (like "deployments always available").

**Engineer / developer** — A person who designs, writes and looks after software. *(explained fully in "Importance" above)*

**Changeset / batching** — A *changeset* is the set of changes released together. When feedback is slow, people batch many changes into one release; large changesets are harder to debug because the cause could be anything inside.

**Principal Engineer** — One of the most senior technical roles at a company. *(explained fully in "Importance" above)*

**Automated quality gates / evidence** — Machine-checked conditions that decide whether a release may advance. The system should *know*, from real data, rather than *guess*.

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**Audit / auditable** — To audit is to look back and check exactly what happened, who did it and when. *(explained fully in "Importance" above)*

**SOC2 / ISO 27001** — Two widely used security and audit certifications. They require proving who changed production, when and why. "We think we deployed X last Tuesday" fails such an audit.

**PCI-DSS / compliance** — *Payment Card Industry Data Security Standard*: rules every company handling credit-card data must follow (encryption, access control, audit trails). *(explained fully in "Designing a Production Deployment Pipeline from Scratch" above)*

**Hotfix / broken main pipeline** — A *hotfix* is an urgent, small fix released outside the normal schedule. *(explained fully in "Common Senior Engineer Mistakes" above)*

**DORA metrics** — *DevOps Research and Assessment* is a long-running research programme (now part of Google) that found four numbers predict how well a software team delivers. *(explained fully in "Deployment Frequency as a Technical Metric" above)*

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**Staging environment** — A practice copy of production where a new version is tried out with test data before real users get it. *(explained fully in "Intuition" above)*

</details>

Deployment infrastructure is a platform team product. The internal customers are the engineers who deploy services. The SLA of the CI/CD platform is: every engineer can deploy safely, frequently, and confidently, with fast feedback when something goes wrong.

**The four properties of a world-class deployment pipeline:**

1. **Fast feedback.** CI must complete in under 10 minutes for the common case. If feedback is slow, engineers batch changes (to avoid waiting) and deploy larger changesets — which are harder to debug. Fast CI incentivizes small, frequent commits.

2. **Safe deployment.** Every production deployment must have automated quality gates. The system must know (not guess) when a deployment is safe to advance. "It passed staging" is not sufficient; real user behavior in production is the only true signal.

3. **Instant rollback.** If a deploy is bad, recovery must take minutes, not hours. This is a design requirement, not an afterthought. It must be tested regularly.

4. **Full auditability.** Every change to production must be traceable to a commit, a PR, a reviewer, and a CI run. In a PCI/SOC2/ISO 27001 world: "we think we deployed X last Tuesday but we're not sure" is an audit failure.

**The Principal Engineer's pipeline questions:**
- Can any engineer deploy to production independently, safely, and without risk of taking down other teams' services? (If no: the deployment process is a bottleneck or a risk.)
- How long does it take from a "production emergency hotfix" commit to deployed in production? (It should be under 15 minutes — if it takes 2 hours, incidents get worse.)
- What percentage of production outages are caused by bad deployments? (Elite teams: < 15%. Measure it. DORA.)
- Can you tell me what code is running in production right now, who deployed it, and when? (If not: you don't have GitOps.)

---

## Architecture Review Questions

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Architecture review** — A meeting or checklist in which senior engineers examine a design for risks before (or after) it is built. This list is a checklist you can apply to your own pipeline.

**Container image** — A read-only package (a template) from which containers are started. *(explained fully in "Learning Objectives" above)*

**SHA / commit hash / git SHA** — A long, unique code made from a commit's contents, such as `a1b2c3d4e5...`. *(explained fully in "The Complete Pipeline" above)*

**Mutable tag (latest)** — A tag that can be re-pointed to another image later, so `payment-service:latest` today and tomorrow may be different programs. *(explained fully in "Common Beginner Mistakes" above)*

**Pipeline-as-code** — Writing the pipeline as a text file stored in the repository next to the code (`.github/workflows/*.yaml`; the `*` is a wildcard for any file name). *(explained fully in "Pipeline-as-Code vs GUI-Based Pipelines" above)*

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses. *(explained fully in "Learning Objectives" above)*

**cosign / Sigstore / Rekor / keyless signing** — *cosign* digitally signs container images (project: Sigstore). *Rekor* is the public append-only log of signatures; *keyless* signing proves identity through the build job's OIDC token instead of a private key. Note: `COSIGN_EXPERIMENTAL` is no longer needed in cosign 2.x. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**syncPolicy: automated, prune, selfHeal, allowEmpty** — Rules for syncing. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Progressive delivery** — Releasing a change gradually (1%, then 10%, then 50%...) while automatically checking health at every step, instead of switching everything at once. *(explained fully in "Learning Objectives" above)*

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Blue-green deployment** — Running two full copies of production: "blue" (current) and "green" (new). *(explained fully in "Learning Objectives" above)*

**Business-level metrics** — Numbers about whether the product's real purpose is being achieved (payments succeeded), as opposed to technical ones such as HTTP success. *(explained fully in "Common Senior Engineer Mistakes" above)*

**Metric** — A number measured over time that describes how a system is doing, for example requests per second, how many requests failed, or how much memory is used. *(explained fully in "Prerequisites" above)*

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**Secret** — Any sensitive value that must stay private: passwords, API keys (codes that let a program use a service), certificates, tokens. *(explained fully in "Secrets Management in CI/CD" above)*

**Vault / AWS Secrets Manager** — Dedicated services for storing and handing out secrets (passwords, keys) securely, with access control and an audit log. *(explained fully in "Designing a Production Deployment Pipeline from Scratch" above)*

**Sealed Secrets / kubeseal** — A tool that encrypts a Kubernetes secret with the cluster's public key so the encrypted file is safe to commit to Git; only the controller inside the cluster can decrypt it. *(explained fully in "Secrets Management in CI/CD" above)*

**Staging environment** — A practice copy of production where a new version is tried out with test data before real users get it. *(explained fully in "Intuition" above)*

**DORA metrics** — *DevOps Research and Assessment* is a long-running research programme (now part of Google) that found four numbers predict how well a software team delivers. *(explained fully in "Deployment Frequency as a Technical Metric" above)*

</details>

1. Is every Docker image tagged with an immutable identifier (git SHA)? Is `latest` absent from all deployment manifests?
2. Is the deployment pipeline defined as code (YAML in git), not as a GUI configuration?
3. Does CI include: lint, unit tests, integration tests, dependency scan, container scan, and image signing?
4. Is GitOps (ArgoCD/Flux) used for production deployments? Is `selfHeal: true` configured?
5. Is progressive delivery (canary/blue-green) used for production deployments of critical services?
6. What metrics are used as deploy gates? Do they include business metrics, not just technical metrics?
7. What is the rollback procedure? How long does it take? When was it last tested?
8. Are secrets stored outside of git (Vault, AWS Secrets Manager, Sealed Secrets)?
9. Is there a staging environment that mirrors production? Are integration tests run against it automatically?
10. What is the current deployment frequency? Lead time for changes? Change failure rate? Time to restore? (DORA metrics)

---

## Visual / Animation Specification

### Animation 1: GitOps Flow — Code to Production

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Animation specification** — A written description (a storyboard) of an animated diagram that someone could build to teach the idea. It says what appears at each moment in time, so you can picture the sequence without watching it.

**Panels / T= timestamps** — A *panel* is one box in the picture, such as the code repo or the cluster. `T=0`, `T=30s`, `T=10m` mean "time since the start" (`s` seconds, `m` minutes). `T=10:30` means 10 minutes 30 seconds.

**Push (git push)** — Uploading your local commits to the shared copy of the repository on GitHub/GitLab so others (and the automatic pipeline) can see them. *(explained fully in "The Complete Pipeline" above)*

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**Lint / linter** — A tool that reads source code without running it and flags style problems and likely mistakes (unused variables, suspicious patterns). *(explained fully in "Learning Objectives" above)*

**Unit test** — A test of one small piece of code in isolation, such as a single function. *(explained fully in "Learning Objectives" above)*

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses. *(explained fully in "Learning Objectives" above)*

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**Container image** — A read-only package (a template) from which containers are started. *(explained fully in "Learning Objectives" above)*

**Registry (container registry)** — An online storage service for container images, like a library for them. *(explained fully in "Learning Objectives" above)*

**Pushing the image and auto-commit** — When CI finishes, the image goes to the registry and a bot makes a commit in the manifests repo saying `image: sha-a1b2c3d`. That commit is the signal for ArgoCD.

**Manifest** — A file that describes what should run on Kubernetes (which image, how many copies, what settings). *(explained fully in "The Complete Pipeline" above)*

**ArgoCD eye icon / Out of sync / Synced and Healthy** — ArgoCD is drawn as an eye because it *watches* the repository. "Out of sync: desired=sha-a1b2c3d, actual=sha-0a1b2c3" means the repo asks for a newer image than the one running. After syncing, it reports *Synced* (matches Git) and *Healthy* (pods ready).

**Desired state vs actual state** — *Desired state* is what you declared you want; *actual state* is what really runs now. A GitOps tool keeps comparing them and fixes any difference (like a thermostat). *(explained fully in "GitOps Flow" above)*

**Rolling update cycling pods** — Pods of the old version being replaced one by one by new ones, shown with a progress bar.

**Progressive delivery** — Releasing a change gradually (1%, then 10%, then 50%...) while automatically checking health at every step, instead of switching everything at once. *(explained fully in "Learning Objectives" above)*

**Zero manual steps** — The key message of the first animation: from commit to full production takes about 15 minutes, with no human doing anything by hand.

</details>

**Four panels in sequence: Code Repo, CI Pipeline, Manifests Repo, ArgoCD → Cluster.**

**T=0:** Developer pushes commit to `payment-service` repo. Green flash.

**T=30s:** CI pipeline starts. Show stages lighting up in sequence: Lint ✅ (30s) → Unit Tests ✅ (2m) → Security Scan ✅ (2m) → Integration Tests ✅ (5m) → Build Image ✅ (3m).

**T=10m:** Image pushed to registry: `payment-service:sha-a1b2c3d`. Arrow to Manifests Repo. Auto-commit: `image: sha-a1b2c3d`. Manifests repo gets a new green commit dot.

**T=10:30:** ArgoCD (eye icon) detects new commit. "Out of sync: desired=sha-a1b2c3d, actual=sha-0a1b2c3."

**T=11m:** ArgoCD syncs. Kubernetes cluster: rolling update shows pods cycling (old → new). Progress bar: Canary 5% → 15% → 30% → 100%.

**T=15m:** ArgoCD: "Synced and Healthy" ✅. Caption: "15 minutes from commit to 100% production. Zero manual steps."

### Animation 2: Canary Deployment with Automated Rollback

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Traffic meter / arrows** — In the second animation, each arrow is one user request. 95 arrows to v1 and 5 to v2 depict a 5% canary.

**Percentage of traffic** — "v1 100%, v2 0%" means every request is served by v1. *(explained fully in "Blue-Green Deployment" above)*

**Error rate** — The share of requests that fail, as a percentage. *(explained fully in "The Complete Pipeline" above)*

**Latency / p99** — *Latency* is how long a request takes; *p99* is the time that 99% of requests beat (the slow tail); `ms` = milliseconds. *(explained fully in "Canary Deployment" above)*

**Metrics spike / threshold exceeded** — A sudden jump in a chart. When error rate (4.5%) goes past the threshold (1%), Flagger acts, setting the canary weight back to 0%.

**Flagger** — A tool that automates canary releases on Kubernetes. *(explained fully in "The Complete Pipeline" above)*

**Automated rollback** — A rollback that software performs by itself the moment it detects bad numbers, with no human needed. *(explained fully in "Learning Objectives" above)*

**Blast radius (of a release)** — How many users or systems are hurt if this particular release is bad. *(explained fully in "Trade-offs" above)*

</details>

**Traffic meter: 100 incoming arrows. Service boxes: v1 (blue) and v2 (green).**

**Phase 1 (5%):** 95 arrows → v1, 5 arrows → v2. Metrics panel: error_rate=0.1%, latency=120ms. ✅

**Phase 2 (15%):** 85 arrows → v1, 15 arrows → v2. Metrics: error_rate=0.2%, latency=130ms. ✅ Flagger: "Advancing to 30%."

**Phase 3 (30%):** 70 arrows → v1, 30 arrows → v2. Suddenly: v2 metrics spike RED. Error rate: 4.5%. Latency: 800ms.

**Flagger alert:** Red banner. "Threshold exceeded: error_rate=4.5% > 1%. ROLLBACK." Arrow: weight back to 0%.

**Result:** All 100 arrows → v1. v2: zero traffic. "Rollback complete in 45 seconds."

**Caption:** "30% of users were exposed to the bug. Automatic rollback. v2 never reached 100%."

---

## Hands-On Tutorial

### Build a Complete CI Pipeline

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**GitHub Actions workflow file** — The YAML file in `.github/workflows/` that defines a pipeline: `name`, `on` (triggers such as push or pull_request) and `jobs`. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Workflow-level env / github.repository** — `env:` at the top level defines variables available to all jobs. `REGISTRY: ghcr.io` names the registry; `IMAGE_NAME: ${{ github.repository }}` fills in the current repo's name (like `company/payment-service`).

**env / environment variable** — An *environment variable* is a named setting given to a program from outside (e.g. `DB_URL=...`); `env:` sets them in a workflow. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Job / steps / runs-on / needs** — A *job* is a group of steps on one runner machine (`runs-on`); `needs:` makes a job wait for another, and jobs without `needs` between them run in parallel. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**uses / with / name / run** — Step keywords: `name` (label), `uses` (run a ready-made action such as `actions/checkout@v4`), `with` (its inputs), `run` (shell commands; `|` begins a multi-line script). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Pinning to a SHA / mutable tag** — *Pinning* means referring to an exact immutable version. *(explained fully in "Production Considerations" above)*

**setup-go / golangci-lint-action** — Ready-made actions: `actions/setup-go@v5` installs the Go language at the chosen version (`go-version: '1.22'`; `cache: true` saves downloaded libraries between runs); `golangci/golangci-lint-action@v4` runs the Go linter (`version: v1.57`).

**golangci-lint, eslint, flake8, checkstyle** — Linters per language: `golangci-lint` (Go), `eslint` (JavaScript/Node.js), `flake8` (Python), Checkstyle via `./mvnw` (Java). Lines starting with `#` are comments for humans. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**services (sidecar containers for a job)** — A GitHub Actions feature that starts helper containers (a database, a cache) next to your test job so integration tests have real dependencies to talk to. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**postgres:15-alpine / sslmode=disable** — The same database as before in its small Alpine form. `?sslmode=disable` at the end of the connection URL turns off encrypted connections; acceptable between two containers on one test machine, never for production.

**Health check options** — A health check regularly asks a container whether it is ready (`pg_isready`, `redis-cli ping`); `--health-interval/timeout/retries` set how often, how long to wait, and how many failures are allowed. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**go test and its flags** — `go test ./...` runs a Go project's tests; `-race` hunts data races, `-coverprofile`/`-covermode=atomic` record coverage, `-timeout` caps duration, `-v` prints details. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Code coverage / coverage gate** — The percentage of your code lines that are executed by at least one test. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Shell tools: pipe, $(), grep, awk, sed, bc, tail** — Small shell commands chained together: `|` (pipe output onward), `$(...)` (substitute output), `grep` (filter lines), `awk` (pick columns), `sed` (edit text), `bc` (calculator), `tail` (last lines), `echo` (print). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**[ ... ] || { ...; exit 1; }** — Shell logic. `[ test ]` checks a condition, `||` means "or else do the next thing", and `{ ...; }` groups commands. So: if coverage is not at least 80, print a message and exit with failure. `-eq 1` means "equals 1" (`bc` prints 1 for true).

**Exit code (exit 1)** — Every command ends with a number. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses. *(explained fully in "Learning Objectives" above)*

**trivy-action / trufflehog (as actions)** — Ready-made actions that run Trivy (`scan-type: 'fs'`, `scan-ref: '.'` = the current folder, `exit-code: '1'` = fail on findings) and TruffleHog (searches commits between `base: main` and `head: HEAD` for secrets). *Note:* `@master` is a moving reference, which contradicts the SHA-pinning advice earlier in the chapter.

**Secret scan** — A check that searches code and commits for accidentally included passwords or keys. *(explained fully in "Designing a Production Deployment Pipeline from Scratch" above)*

**if: condition / github.event_name / github.ref** — `if:` makes a job conditional. Here it only runs when the event is a push (not a pull request) and the branch is `main` (`refs/heads/main`), so images are published only from the main branch. `&&` means "and".

**OIDC / permissions** — *OIDC* lets one system prove its identity to another with a short-lived signed token instead of a stored password; `permissions:` limits what a job may do (least privilege). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**outputs / steps.build.outputs.digest** — A job can export values for later steps. The build step (`id: build`) outputs the image's *digest*, a fingerprint of its exact contents (like `sha256:...`), which is even more precise than a tag.

**setup-buildx / login-action / GITHUB_TOKEN / github.actor** — `docker/setup-buildx-action` prepares Docker's advanced builder; `docker/login-action` logs into the registry with `username: ${{ github.actor }}` (whoever started the run) and `password: ${{ secrets.GITHUB_TOKEN }}` (a temporary token GitHub creates for each run).

**docker/build-push-action and its options** — The `docker/build-push-action` builds an image and pushes it (`context`, `push`, `tags`, `platforms`, `cache-from/cache-to` choose what, where and how). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**${{ github.sha }} / expressions** — In workflow files, `${{ ... }}` is a placeholder GitHub fills in while running, e.g. `github.sha` (the commit's SHA) or `secrets.NAME` (a stored secret). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**cosign / Sigstore / Rekor / keyless signing** — *cosign* digitally signs container images (project: Sigstore). *Rekor* is the public append-only log of signatures; *keyless* signing proves identity through the build job's OIDC token instead of a private key. Note: `COSIGN_EXPERIMENTAL` is no longer needed in cosign 2.x. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**cosign-installer / cosign sign --yes / digest signing** — `sigstore/cosign-installer` installs cosign. `--yes` skips the confirmation question, needed in automation. Signing `image@digest` (rather than `image:tag`) is safer, since a tag can move but a digest cannot.

**Update k8s-manifests step** — Clones the manifests repo using a token (`x-access-token:${{ secrets.MANIFESTS_TOKEN }}@github.com/...` embeds it in the address), sets the bot identity with `git config user.email` and `user.name` (commits must have an author), edits the image tag, commits with `[ci skip]` and pushes. ArgoCD takes over from there.

**kustomize edit set image** — A command that changes the image name and tag inside a `kustomization.yaml` for you, in a safe structured way. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**git clone / add / commit / push** — `git clone` (download a repo), `git add .` (stage changes), `git commit -m` (save with a message), `git push` (upload). *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**[ci skip]** — A convention: writing this in a commit message tells the CI system not to start a pipeline for it. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Credentials / blast radius** — *Credentials* are secrets (passwords, keys, tokens) that prove who you are. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**latest tag** — A conventional tag that points to "the newest" image. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

</details>

```yaml
# .github/workflows/ci-cd.yaml
name: CI/CD Pipeline
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11  # SHA-pinned
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v4
        with:
          version: v1.57

  test:
    runs-on: ubuntu-latest
    needs: lint
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_DB: testdb
          POSTGRES_PASSWORD: testpass
        options: --health-cmd pg_isready --health-interval 10s --health-retries 5
    steps:
      - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
          cache: true  # caches go module downloads
      - name: Run tests
        env:
          DATABASE_URL: postgres://postgres:testpass@localhost:5432/testdb?sslmode=disable
        run: |
          go test ./... -race -coverprofile=coverage.out -timeout 10m
      - name: Coverage gate
        run: |
          COVERAGE=$(go tool cover -func=coverage.out | grep ^total | awk '{print $3}' | tr -d '%')
          echo "Coverage: ${COVERAGE}%"
          [ $(echo "$COVERAGE >= 80" | bc) -eq 1 ] || { echo "Coverage below 80%"; exit 1; }

  security:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11
      - name: Scan filesystem for vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'HIGH,CRITICAL'
          exit-code: '1'
      - name: Check for secrets in code
        uses: trufflesecurity/trufflehog@v3
        with:
          path: ./
          base: main
          head: HEAD

  build-push:
    runs-on: ubuntu-latest
    needs: [test, security]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
      id-token: write  # for cosign keyless signing
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
    steps:
      - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push
        id: build
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
      - name: Install cosign
        uses: sigstore/cosign-installer@v3
      - name: Sign image
        run: |
          cosign sign --yes \
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ steps.build.outputs.digest }}
      - name: Update k8s-manifests
        run: |
          git clone https://x-access-token:${{ secrets.MANIFESTS_TOKEN }}@github.com/company/k8s-manifests
          cd k8s-manifests
          kustomize edit set image \
            payment-service=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          git config user.email "ci@company.com"
          git config user.name "CI Bot"
          git add .
          git commit -m "chore: update payment-service to ${{ github.sha }} [ci skip]"
          git push
```

---

## Exercises

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Conceptual / Architecture / Quantitative exercises** — Practice questions grouped by kind. *Conceptual* checks that you understand definitions; *Architecture* asks you to design something; *Quantitative* asks you to calculate with numbers.

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**Continuous Delivery (CD)** — Taking CI one step further: every change that passes the tests is automatically packaged and made ready to release, but a human still presses the final "release" button. *(explained fully in "Learning Objectives" above)*

**Continuous Deployment (CD)** — Like continuous delivery, but with no human button: every change that passes all checks goes to production automatically. *(explained fully in "Learning Objectives" above)*

**Stopping at delivery rather than deployment** — Some businesses need a human decision before release (regulated products, coordinated launch dates, an approval from a compliance officer). They stop at continuous delivery: every change is ready, but a person approves production.

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**Pull vs push model** — In a *push* model an outside system (the CI pipeline) pushes changes into the cluster, so it needs powerful keys to the cluster. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Blue-green deployment** — Running two full copies of production: "blue" (current) and "green" (new). *(explained fully in "Learning Objectives" above)*

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Feature flag** — An on/off switch inside the code that decides whether a feature is active. *(explained fully in "Learning Objectives" above)*

**SBOM (Software Bill of Materials)** — A complete ingredient list of a program: every library and component inside it, with versions. *(explained fully in "Learning Objectives" above)*

**Log4Shell / log4j** — *log4j* is a very widely used Java logging library. *(explained fully in "6. Supply Chain Security" above)*

**PCI-DSS / compliance** — *Payment Card Industry Data Security Standard*: rules every company handling credit-card data must follow (encryption, access control, audit trails). *(explained fully in "Designing a Production Deployment Pipeline from Scratch" above)*

**Secret** — Any sensitive value that must stay private: passwords, API keys (codes that let a program use a service), certificates, tokens. *(explained fully in "Secrets Management in CI/CD" above)*

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**Engineers skipping local tests** — When CI is slow, people stop running tests themselves and "use CI as the test runner", which makes it slower still (a vicious circle).

**Staging bug vs clean canary** — Exercise 8's puzzle: staging shows a defect that production does not, while the 5% canary looks healthy. You must reason about *which environment is more trustworthy* and what the difference might be (data, load, configuration).

**RPS (requests per second)** — How many requests a service receives each second, a common measure of load. 10,000 RPS means ten thousand requests arrive every second.

**Canary timing arithmetic** — Time to reach 100% = number of steps x minutes per step. Users on the canary at a given weight = total RPS x weight (as a fraction: 30% = 0.30).

**Monthly runner cost arithmetic** — Cost = minutes per run x price per minute x runs per day x days per month (use 30). Savings = old cost - new cost.

</details>

**Conceptual:**
1. Explain the difference between Continuous Integration, Continuous Delivery, and Continuous Deployment. Give one scenario where you would stop at CD (Delivery) rather than CD (Deployment).
2. What is GitOps? How does it differ from traditional CI/CD push-to-cluster deployments? What specific security property does GitOps improve?
3. Compare blue-green deployments and canary releases. When is each the right choice?
4. What is a feature flag? Give three use cases for feature flags in a production microservices platform.
5. What is SBOM? What specific incident demonstrates why SBOM matters for large organizations?

**Architecture:**
6. Design the complete CI/CD pipeline for a payment service that must comply with PCI-DSS. Include: CI stages, secret management, deployment strategy, rollback procedure, and audit requirements.
7. A team's CI pipeline takes 45 minutes. Engineers skip tests locally and push directly to get CI results. How would you redesign the pipeline to bring it under 10 minutes?
8. Your staging environment is showing a bug that doesn't reproduce in production. But your canary is at 5% and showing clean metrics. How do you decide whether to advance the canary or roll back?

**Quantitative:**
9. Your canary analysis window is 5 minutes, step weight is 10%, and you start at 5%. How many minutes does it take to reach 100% if all checks pass? How many users experience the canary version when it's at 30% with 10,000 RPS?
10. Your CI pipeline costs $0.008/minute on GitHub-hosted runners. Current pipeline: 45 minutes per run. 50 runs per day. Monthly cost? If you reduce to 12 minutes per run with self-hosted runners at $0.001/minute (same 50 runs/day), what is the monthly savings?

---

## Solutions

### Exercise 9

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Solution** — A worked answer. Read the question and try it yourself first.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Percentage of traffic** — "v1 100%, v2 0%" means every request is served by v1. *(explained fully in "Blue-Green Deployment" above)*

**RPS (requests per second)** — How many requests a service receives each second, a common measure of load. *(explained fully in "Exercises" above)*

**Bold numbers and "minimum"** — The bold figures are final answers. "Minimum" means the quickest case where every check passes first time; any failed check or longer wait makes it slower.

**Canary timing arithmetic** — Time to reach 100% = number of steps x minutes per step. *(explained fully in "Exercises" above)*

**Trade-off** — A situation where improving one thing costs you another. *(explained fully in "Learning Objectives" above)*

</details>

**Time to 100%:**
- Start: 5%
- Steps: 5% → 15% → 25% → 35% → 45% → 55% → 65% → 75% → 85% → 95% → 100%
- That's 10 increment steps × 5 minutes each = **50 minutes minimum** to reach 100%
  (5 minute analysis window per step × 10 steps from 5% to 100%)

**Users at 30% canary, 10,000 RPS:**
- 10,000 × 0.30 = **3,000 RPS hitting v2** (the canary version)
- 7,000 RPS → v1

### Exercise 10

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Monthly runner cost arithmetic** — Cost = minutes per run x price per minute x runs per day x days per month (use 30). *(explained fully in "Exercises" above)*

**Self-hosted runners / vCPU / RAM / pricing** — *Hosted* runners are machines GitHub rents out per minute ($0.008/min for 2 vCPU, 7 GB RAM); *self-hosted* runners are bigger machines you provide yourself, much cheaper under heavy use. *(explained fully in "7. Pipeline Performance Optimization" above)*

**Bold numbers and "minimum"** — The bold figures are final answers. *(explained fully in "Exercise 9" above)*

**Percentage reduction** — (old - new) / old x 100. (540 - 18) / 540 is 0.967, so about 97%.

**ROI (return on investment)** — How much you gain compared to what you spend. Here the savings come from faster, cheaper pipelines; the added benefit is less developer waiting time.

</details>

**Current cost:**
- 45 min × $0.008/min × 50 runs/day × 30 days = **$540/month**

**Optimized cost:**
- 12 min × $0.001/min × 50 runs/day × 30 days = **$18/month**

**Monthly savings: $522** (97% cost reduction)

The ROI of pipeline optimization compounds: faster pipelines also mean developers spend less time waiting, increasing effective engineering hours.

---

## Interview Questions

### Beginner

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Interview question levels** — Interview questions are grouped by seniority. *Beginner* tests the basic vocabulary; *Senior* tests the ability to explain and compare options; *Staff* tests design across many teams; *Principal* tests strategy, organisation and company-wide trade-offs.

**CI (Continuous Integration)** — The habit of merging every engineer's code changes into the shared main copy many times a day, with a machine automatically building and testing each merge. *(explained fully in "Learning Objectives" above)*

**Continuous Delivery (CD)** — Taking CI one step further: every change that passes the tests is automatically packaged and made ready to release, but a human still presses the final "release" button. *(explained fully in "Learning Objectives" above)*

**Immutable image** — An image that is never altered after it is built; fixes produce a new image with a new tag. That is why `latest`, which is re-pointed, is a bad production tag.

**Mutable tag (latest)** — A tag that can be re-pointed to another image later, so `payment-service:latest` today and tomorrow may be different programs. *(explained fully in "Common Beginner Mistakes" above)*

**Readiness probe** — A check Kubernetes runs on each pod (for instance, asking it to answer on an HTTP address) to decide whether it can receive traffic. New pods get requests only after they pass, so a release does not send users to a pod that is still starting up.

**Tag (image tag)** — A short label attached to a version of an image so you can refer to it, like `payment:1.4` or `payment:sha-a1b2c3d`. *(explained fully in "The Complete Pipeline" above)*

**Rollout / full rollout** — The process of releasing a version to users. *(explained fully in "Mental Model" above)*

</details>

- What is the difference between CI and CD?
- What does it mean for a Docker image to be immutable? Why is `latest` a bad tag for production?
- What is a readiness probe? How does it relate to deployment safety?

### Senior

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**Pull vs push model** — In a *push* model an outside system (the CI pipeline) pushes changes into the cluster, so it needs powerful keys to the cluster. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Metric** — A number measured over time that describes how a system is doing, for example requests per second, how many requests failed, or how much memory is used. *(explained fully in "Prerequisites" above)*

**Feature flag** — An on/off switch inside the code that decides whether a feature is active. *(explained fully in "Learning Objectives" above)*

**Promotion model / build once** — *Promoting* means moving the very same, unchanged image through dev, then staging, then production. *(explained fully in "5. Environment Strategy" above)*

**Container image** — A read-only package (a template) from which containers are started. *(explained fully in "Learning Objectives" above)*

</details>

- Explain the GitOps model. How is it different from pushing deployments from CI?
- Walk through a canary deployment. What metrics determine whether to advance or roll back?
- What is a feature flag? When should you use it instead of a canary deployment?
- Why should you build a Docker image once and promote it across environments, rather than rebuilding per environment?

### Staff

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Platform / Kubernetes-native** — A *platform* is the shared foundation that many services run on. *(explained fully in "Learning Objectives" above)*

**Microservices, engineers, and scale in design questions** — "30 microservices, 200 engineers" describes the size of the organisation. At that size you need standard templates, shared pipelines and strong automation because no one can review every deployment by hand.

**Deploy gate configuration** — The settings that decide when a canary advances or rolls back: which metrics, thresholds, step sizes and wait times. If a bad release reaches 50%, the gates were too loose or too slow.

**SLSA provenance** — *Provenance* is a record of where something came from and how it was made (which code, which build machine). *(explained fully in "Learning Objectives" above)*

**SLSA provenance vs signing** — *Signing* proves who produced an artifact; *provenance* describes how (source commit, builder, steps). Together they let production refuse anything not produced by the trusted pipeline from reviewed code.

**cosign / Sigstore / Rekor / keyless signing** — *cosign* digitally signs container images (project: Sigstore). *Rekor* is the public append-only log of signatures; *keyless* signing proves identity through the build job's OIDC token instead of a private key. Note: `COSIGN_EXPERIMENTAL` is no longer needed in cosign 2.x. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Supply chain security** — Protecting every step between writing code and running it (the libraries you download, the build machines, the stored images) from tampering. *(explained fully in "Learning Objectives" above)*

</details>

- Design the CI/CD pipeline for a Kubernetes-native platform: 30 microservices, 200 engineers. Address: build speed, secret management, deployment strategy, and rollback.
- A bad deployment reached 50% canary before the automated rollback fired. What does this tell you about your deploy gate configuration? How do you improve it?
- Explain SLSA provenance and cosign image signing. How do they defend against supply chain attacks?

### Principal

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Technical roadmap vs organisational blockers** — A *roadmap* is an ordered plan of improvements over time. *Organisational blockers* are non-technical obstacles: approvals, change-control meetings, fear of failure, ownership boundaries.

**Region / regional failover / multi-region** — A *region* is a geographic cluster of data centres (for example US-East). *Failover* means automatically moving traffic to a healthy copy when one fails. *Multi-region* systems run in several regions so that losing an entire region does not stop the service. Deploying to 5 regions means releasing region by region so one bad release cannot hit everyone at once.

**PCI-DSS / compliance** — *Payment Card Industry Data Security Standard*: rules every company handling credit-card data must follow (encryption, access control, audit trails). *(explained fully in "Designing a Production Deployment Pipeline from Scratch" above)*

**Audit / auditable** — To audit is to look back and check exactly what happened, who did it and when. *(explained fully in "Importance" above)*

**"Staging tests everything" counter-argument** — Staging differs from production in data volume, real user behaviour, traffic patterns, third-party systems and configuration. A canary catches failures that appear only under those real conditions: memory leaks, slow queries at scale, odd user input.

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Staging environment** — A practice copy of production where a new version is tried out with test data before real users get it. *(explained fully in "Intuition" above)*

</details>

- Your organization deploys once per sprint (every 2 weeks). Leadership wants to move to daily deployments. What is the technical roadmap? What are the organizational blockers?
- Design a global deployment system for a financial platform: 100 microservices, 5 regions, PCI-DSS compliance, zero-downtime during regional failover. Address: pipeline, deployment strategy, audit trail, and rollback.
- A Principal Engineer argues that canary deployments are unnecessary because "staging tests everything." Write the counter-argument with specific failure modes that canary catches that staging misses.

---

## Summary

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Trust-building machine** — The chapter's one-line idea: every stage of the pipeline adds evidence, and only a version with enough evidence is allowed to reach more users.

**Pipeline** — A fixed, automatic chain of steps that every code change goes through on its way to users, for example check style, run tests, build, deploy. *(explained fully in "Importance" above)*

**Lint / linter** — A tool that reads source code without running it and flags style problems and likely mistakes (unused variables, suspicious patterns). *(explained fully in "Learning Objectives" above)*

**Unit test** — A test of one small piece of code in isolation, such as a single function. *(explained fully in "Learning Objectives" above)*

**Code coverage / coverage gate** — The percentage of your code lines that are executed by at least one test. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Integration test** — A test that checks several pieces working together, often including real helpers like a database. *(explained fully in "Learning Objectives" above)*

**Security scan** — An automatic check that looks for known security weaknesses in your code or in the libraries it uses. *(explained fully in "Learning Objectives" above)*

**SAST (and semgrep, gosec, bandit)** — *Static Application Security Testing*: reading source code, without running it, to find insecure patterns (tools: semgrep, gosec, bandit). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Multi-stage build / AS builder / COPY --from** — A Dockerfile with several `FROM` stages: build tools live in the first, and only the finished program is copied into a clean, minimal final image. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**SHA / commit hash / git SHA** — A long, unique code made from a commit's contents, such as `a1b2c3d4e5...`. *(explained fully in "The Complete Pipeline" above)*

**cosign / Sigstore / Rekor / keyless signing** — *cosign* digitally signs container images (project: Sigstore). *Rekor* is the public append-only log of signatures; *keyless* signing proves identity through the build job's OIDC token instead of a private key. Note: `COSIGN_EXPERIMENTAL` is no longer needed in cosign 2.x. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**SBOM (Software Bill of Materials)** — A complete ingredient list of a program: every library and component inside it, with versions. *(explained fully in "Learning Objectives" above)*

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**ArgoCD** — A tool that runs inside Kubernetes, watches a Git repository, and makes the cluster match what Git describes. *(explained fully in "Learning Objectives" above)*

**kubectl** — The command-line tool used to talk to a Kubernetes cluster ("kube control"). *(explained fully in "GitOps Flow" above)*

**Blue-green deployment** — Running two full copies of production: "blue" (current) and "green" (new). *(explained fully in "Learning Objectives" above)*

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**Flagger** — A tool that automates canary releases on Kubernetes. *(explained fully in "The Complete Pipeline" above)*

**Feature flag** — An on/off switch inside the code that decides whether a feature is active. *(explained fully in "Learning Objectives" above)*

**Digital signature / signed image** — A piece of data, created with a secret key, that proves who made something and that it has not been changed since. *(explained fully in "Learning Objectives" above)*

**Admission webhook / policy enforcement** — Kubernetes lets an *admission webhook* inspect every new object just before it is created and accept or reject it. *(explained fully in "6. Supply Chain Security" above)*

**SLSA provenance** — *Provenance* is a record of where something came from and how it was made (which code, which build machine). *(explained fully in "Learning Objectives" above)*

**Automated rollback** — A rollback that software performs by itself the moment it detects bad numbers, with no human needed. *(explained fully in "Learning Objectives" above)*

**Drift** — When the real system slowly stops matching what is written down, usually because someone changed it by hand. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**DORA metrics** — *DevOps Research and Assessment* is a long-running research programme (now part of Google) that found four numbers predict how well a software team delivers. *(explained fully in "Deployment Frequency as a Technical Metric" above)*

**MTTR (Mean Time To Restore)** — The average time to get service working again after a failure. *(explained fully in "Deployment Frequency as a Technical Metric" above)*

</details>

A CI/CD pipeline is a trust-building machine — each stage adds evidence that an artifact is safe to deploy:

- **CI pipeline stages:** Lint → Unit Test (coverage gate) → Integration Test (with real dependencies) → Security Scan (SAST, dependency scan) → Build (multi-stage Dockerfile, immutable SHA tag) → Container Scan → Sign (cosign) + SBOM.
- **GitOps:** Git is the source of truth for production. ArgoCD pulls from git and reconciles the cluster. Audit = git log. Rollback = git revert. CI cannot directly kubectl-apply to production.
- **Deployment strategies:** Blue-Green (instant switch, 2× infra), Canary (gradual, metrics-gated, Flagger automates), Feature Flag (instant rollback, per-user control, code complexity cost).
- **Supply chain security:** Signed images (cosign + Rekor), SBOM (vulnerability tracking), admission policy (Kyverno: unsigned images rejected), SLSA provenance.
- **Rollback:** Automated (Flagger metrics gate) < 60 seconds. Manual (git revert + ArgoCD) ~3 minutes. Emergency (kubectl rollout undo) ~90 seconds — creates drift, must be reconciled.
- **DORA metrics:** Deployment frequency, lead time, change failure rate, MTTR — the four metrics that measure CI/CD maturity. Elite: multiple deploys/day, lead time < 1 hour, MTTR < 1 hour.

---

## What You Should Now Be Able To Explain

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Immutable / versioned** — *Immutable* means never changed after creation: you make a new version instead of editing the old one. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**SHA / commit hash / git SHA** — A long, unique code made from a commit's contents, such as `a1b2c3d4e5...`. *(explained fully in "The Complete Pipeline" above)*

**Rollback (rolled back)** — Going back to the previous working version after a new version turns out to be bad. *(explained fully in "Importance" above)*

**GitOps** — A way of running infrastructure where the description of what should be running in production is stored in Git, and software continuously makes the real system match it. *(explained fully in "Learning Objectives" above)*

**Pull vs push model** — In a *push* model an outside system (the CI pipeline) pushes changes into the cluster, so it needs powerful keys to the cluster. *(explained fully in "2. GitOps — Git as the Source of Truth" above)*

**Blue-green deployment** — Running two full copies of production: "blue" (current) and "green" (new). *(explained fully in "Learning Objectives" above)*

**Canary deployment** — Releasing a new version to a small slice of users first (say 1% of traffic), watching the numbers, and only then widening it. *(explained fully in "Prerequisites" above)*

**cosign / Sigstore / Rekor / keyless signing** — *cosign* digitally signs container images (project: Sigstore). *Rekor* is the public append-only log of signatures; *keyless* signing proves identity through the build job's OIDC token instead of a private key. Note: `COSIGN_EXPERIMENTAL` is no longer needed in cosign 2.x. *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**OIDC / permissions** — *OIDC* lets one system prove its identity to another with a short-lived signed token instead of a stored password; `permissions:` limits what a job may do (least privilege). *(explained fully in "1. Continuous Integration — Build Fast, Fail Fast" above)*

**Append-only log** — A record where new entries can be added but old ones never changed or deleted, which makes it trustworthy as evidence. *(explained fully in "6. Supply Chain Security" above)*

**Promotion model / build once** — *Promoting* means moving the very same, unchanged image through dev, then staging, then production. *(explained fully in "5. Environment Strategy" above)*

**DORA metrics** — *DevOps Research and Assessment* is a long-running research programme (now part of Google) that found four numbers predict how well a software team delivers. *(explained fully in "Deployment Frequency as a Technical Metric" above)*

</details>

- ✅ Why immutable image tags (git SHA) are required for reproducible deployments and rollback
- ✅ The exact GitOps pull model and why it's more secure than pushing from CI
- ✅ The difference between blue-green (instant switch) and canary (gradual, metrics-gated)
- ✅ How cosign keyless signing works (OIDC → Rekor transparency log — no private key management)
- ✅ Why building the image once and promoting it prevents "works in staging, fails in production"
- ✅ The four DORA metrics and what "elite" performance looks like for each

---

## What To Learn Next

<details>
<summary><b>📘 Prerequisites — plain-English explanations of every term in this section (click to expand)</b></summary>

> New to computer science? Read these first. Terms are ordered so each one only builds on the ones before it.

**Saga / CQRS / Event Sourcing** — Three patterns for data consistency across services, the topic of Chapter 18. A *Saga* breaks one big business operation into a series of small local steps, each with an "undo" step if a later one fails. *CQRS* (Command Query Responsibility Segregation) uses separate models for changing data (commands) and reading it (queries) so each can scale independently. *Event Sourcing* stores every change as an event in an append-only list and rebuilds the current state by replaying them.

**2PC (two-phase commit) / atomically** — A protocol that makes several databases agree: first all are asked "can you commit?" (phase 1), and only if all say yes is the commit ordered (phase 2). It is *atomic* (all-or-nothing) but slow and fragile across many services, which is why the next chapter's patterns exist.
- *Example:* an order that must charge a card, reserve stock and send a notification, all succeeding or none.

**Data consistency / long-running transactions** — *Consistency* means different parts of a system agree about the data (an item is not sold twice). A *long-running transaction* spans many services and possibly minutes, so it cannot hold database locks the whole time.

**Event log / read model / write model** — An *event log* is the ordered, never-edited record of everything that happened. The *write model* handles changes; the *read model* is a copy shaped for fast queries.

**Service / microservice** — A program that does one clear job (for example "take payments" or "manage orders") and that other programs call over a network. *(explained fully in "Prerequisites" above)*

**Order, inventory and notification services** — The example of three separate services: *order* records the purchase, *inventory* tracks stock, *notification* sends messages (email or SMS). Making one payment touch all three "atomically" is the hard problem.

</details>

**Chapter 18 — Microservice Patterns: Saga, CQRS, and Event Sourcing.** You now know how services are deployed safely. Chapter 18 covers how distributed services maintain data consistency without 2PC (two-phase commit): the Saga pattern for long-running transactions across services, CQRS (Command Query Responsibility Segregation) for separating read and write models to enable independent scaling, and Event Sourcing for rebuilding state from an immutable event log. The chapter where "how do I make a payment that involves order service, inventory service, and notification service — all atomically?" gets a real answer.
