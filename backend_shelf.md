# The Backend Shelf

*A reading roadmap for [Backend from First Principles](https://youtube.com/playlist?list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1) — mapped chapter-by-chapter to the books that already cover it.*

25 videos, mapped chapter-by-chapter to the books that already cover them. Read the chapter when you reach that video — not the book before you start.

## Two spine books

Two books do most of the work. Read **Designing Data-Intensive Applications** straight through once — it's the closest thing to a spine this whole series has. Read **Architecture Patterns with Python** straight through too, since it's the Python-native version of everything in the "controllers / services / repositories" video. Everything else below is a shelf: dip into the one chapter named next to a video only once you've actually watched it and hit the question it answers.

| Spine book | Author | Why |
|---|---|---|
| **Designing Data-Intensive Applications** | Martin Kleppmann | Storage, encoding, replication, partitioning, consistency — the theory under videos 7, 12–15, and 21. |
| **Architecture Patterns with Python** | Percival & Gregory — free at cosmicpython.com | Repository, service layer, dependency injection — in Python, which is exactly video 10's topic. |

---

## §1 Orientation

**Videos 1, 2, 4 — Roadmap · Walk the path · Benefits of first principles**
No chapters — these three are framing and motivation, not technical content. Skip straight to video 5.

**Video 3 — What is a Backend? (19:01)** — *optional*
- [ ] **DDIA** — *Designing Data-Intensive Applications*, Ch. 1, "Reliable, Scalable, and Maintainable Applications"
  Same framing as the video, argued from a book instead of a whiteboard. Optional, not essential.

## §2 Protocols & Interfaces

**Video 5 — Understanding HTTP (1:18:13)**
- [ ] **HPBN** — *High Performance Browser Networking*, "Brief History of HTTP," "HTTP/1.X," "HTTP/2" (free at hpbn.co)
  Same material, plus the wire-level detail (head-of-line blocking, multiplexing) the video doesn't have time for.

**Video 6 — Routing in Backend (24:04)**
- [ ] **PoEAA** — *Patterns of Enterprise Application Architecture*, "Front Controller" pattern entry
  The pattern this video is describing, under its original name.
- [ ] **REST** — *RESTful Web APIs*, chapter on resource & URI design
  Naming and nesting routes so they still make sense a year later.

**Video 7 — Serialization and Deserialization (21:48)**
- [ ] **DDIA** — *Designing Data-Intensive Applications*, Ch. 4, "Encoding and Evolution"
  JSON vs. Protobuf vs. Avro, and why schema evolution is the part everyone gets wrong.

## §3 Application Architecture

**Video 9 — Validations and Transformations (42:48)**
- [ ] **SEC·D** — *Secure by Design* (Johnsson, Deogun & Sawano), chapter on validating at the boundary
  Treats validation as a domain-modeling decision, not a middleware afterthought.

**Video 10 — Controllers, Services, Repositories, Middleware, Request Context (59:57)**
- [ ] **PoEAA** — *Patterns of Enterprise Application Architecture*, "Service Layer" and "Repository" pattern entries
  Literally where these two names came from — read this before anything else on this list.
- [ ] **APwP** — *Architecture Patterns with Python*, "Repository Pattern," "Service Layer," "Dependency Injection"
  The same three ideas, in Python, free — your second spine book.

**Video 11 — Complete REST API Design (2:03:34)**
- [ ] **REST** — *RESTful Web APIs*, most of the book
  Pagination, hypermedia, versioning, resource modeling — the video's whole syllabus, expanded.
- [ ] **PoEAA** — *Patterns of Enterprise Application Architecture*, "Data Transfer Object" pattern entry
  Why your API payload shape shouldn't be your database row shape.

## §4 The Data Layer

**Video 12 — Mastering Databases with Postgres (2:45:25)**
- [ ] **DB·INT** — *Database Internals* (Alex Petrov), Part I, "Storage Engines"
  How the B-tree and WAL you rely on every day actually work.
- [ ] **DDIA** — *Designing Data-Intensive Applications*, Ch. 3 "Storage and Retrieval," Ch. 7 "Transactions"
  Why "ACID" is really four separate promises, and isolation levels are a spectrum, not a switch.

**Video 13 — Caching (1:04:23)**
- [ ] **WSSE** — *Web Scalability for Startup Engineers* (Artur Ejsmont), caching chapter
  Cache layering and invalidation strategy, written for the scale you'll actually hit first.
- [ ] **DDIA** — *Designing Data-Intensive Applications*, Ch. 3, index/cache sections
  A cache is just an index with a cheaper, lossier consistency story.

**Video 14 — Task Queues and Background Jobs (55:47)**
- [ ] **EIP** — *Enterprise Integration Patterns* (Hohpe & Woolf), "Message Queue," "Point-to-Point Channel"
  The vocabulary every task-queue library (Celery, BullMQ, Sidekiq…) quietly reimplements.
- [ ] **DDIA** — *Designing Data-Intensive Applications*, Ch. 11, "Stream Processing"
  For the moment a "background job" quietly turns into an event stream.

**Video 15 — Full-Text Search / Elasticsearch (32:08)**
- [ ] **DDIA** — *Designing Data-Intensive Applications*, Ch. 3, "Full-text search and fuzzy indexes"
  Inverted indexes and relevance ranking, from first principles rather than a product manual.

## §5 Reliability & Operations

**Video 16 — Error Handling and Fault-Tolerant Systems (1:09:25)**
- [ ] **REL·IT** — *Release It!* (Michael Nygard), Part I, "Stability" patterns
  Circuit breaker, timeout, bulkhead, fail fast — this video's direct source material.

**Video 17 — Production-Grade Configuration Management (36:14)**
- [ ] **12FA** — *The Twelve-Factor App*, Factor III, "Config" (free at 12factor.net)
  Four pages that say almost everything the video says.

**Video 18 — Logging, Monitoring and Observability (39:51)**
- [ ] **OBS** — *Observability Engineering* (Majors, Fong-Jones & Miranda), opening chapters
  The modern, post-"three pillars" argument for structured events over ad hoc logs.
- [ ] **SRE** — *Site Reliability Engineering* (Google), "Monitoring Distributed Systems" (free at sre.google)
  How the team that popularized this practice actually runs it.

**Video 19 — Graceful Shutdown (35:56)**
Weak book match — this is mostly a platform/runtime topic. Read your language's signal-handling docs and your orchestrator's lifecycle-hook docs (Kubernetes `preStop`, e.g.) directly; *Release It!*'s stability chapters (above) are the closest general reading.

## §6 Security

**Video 8 — Authentication and Authorization (1:35:57)**
- [ ] **A&B** — *Alice and Bob Learn Application Security* (Tanya Janca), chapters on Authentication, Session Management, Authorization
  Same three topics, with the failure modes attackers actually use.

**Video 20 — Backend Security: Everything You Need to Know (2:50:03)**
- [ ] **A&B** — *Alice and Bob Learn Application Security*, remaining chapters: injection, secrets management, threat modeling
  The rest of the same book, covering the rest of this video.
- [ ] **OWASP** — *OWASP Top 10* — free, industry-maintained checklist (not a book, but essential)
  The list every security review actually gets measured against.

## §7 Scale & Concurrency

**Video 21.1–21.2 — Backend Scaling and Performance Engineering (1:47:31 + 2:18:11)**
- [ ] **DDIA** — *Designing Data-Intensive Applications*, Ch. 5 "Replication," Ch. 6 "Partitioning," Ch. 9 "Consistency and Consensus"
  The theory behind almost every scaling decision this two-part video walks through.
- [ ] **UDS** — *Understanding Distributed Systems* (Roberto Vitillo), load-balancing & scalability chapters
  A shorter, more applied companion when DDIA feels too heavy for a given afternoon.

**Video 22 — Concurrency & Parallelism: IO-Bound vs. CPU-Bound (1:28:06)**
- [ ] **GROK** — *Grokking Concurrency* (Kirill Bobrov), core chapters
  Mirrors this video's own IO-bound/CPU-bound framing almost exactly.

**Video 23.1–23.2 — Object Storage: Everything You Need to Know (1:29:29 + 49:37)**
Weakest book match of the series. Object storage is best learned from your provider's own docs (S3, GCS, R2) — the mechanics are vendor-specific enough that no book stays current. **CNP** — *Cloud Native Patterns* (Cornelia Davis) has one adjacent chapter on data patterns worth a skim, nothing more.

---

*27 checkable readings across 13 books, spanning ~24 hours of shelf time if read cover-to-cover — but you won't, and shouldn't. Watch the video, hit the question it raises, then check off the one chapter that answers it.*

*An interactive version with progress tracking is also available as a [Claude Artifact](https://claude.ai/code/artifact/e90fd702-c8a7-4872-b07d-c62aef3d9114) / [`backend_shelf.html`](backend_shelf.html) in this repo.*
