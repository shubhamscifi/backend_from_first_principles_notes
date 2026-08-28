# 1. Roadmap for backend from first principles

- **Video:** [Roadmap for backend from first principles](https://www.youtube.com/watch?v=0Rwb4Xmlcwc)
- **Channel:** Sriniously
- **Duration:** 31:24 (1884s)
- **Uploaded:** 2024-09-23
- **Views (at fetch time):** 603,044
- **Series context (from description):** "This is the first video in the series 'Backend from first principles', here I go through all the topics that we are going to cover for the rest of the series, so that everyone has a fair idea what to expect."
- **Community link (from description):** Discord — https://discord.gg/NXuybNcvVH
- **Tags (from description):** #backend #nodejs #golang #softwareengineering

## About this video / visual format

This is a single unbroken narration — there is no Q&A and no guest. The entire video is the presenter talking to camera while building a hand-drawn *roadmap* mind-map live in what appears to be **Excalidraw** (visible in the browser tab/URL bar throughout, and in the on-screen toolbar). The presenter's webcam is a small picture-in-picture circle fixed in the bottom-right corner throughout; it never overlaps the whiteboard text, so no occlusion compositing was needed for this video.

Structurally, the board is a **single numbered list, items ① through ㉛**, each item a short topic title in its own ink color, matching the video's 31 chapters exactly (chapter marker N ↔ board item N). Investigation of the raw video (frame probes every ~1–2 minutes) showed the presenter writes noticeably **ahead of the narration** — e.g., item 8 "Request context" is already on the board by minute 6, though that chapter isn't narrated until 14:03; item 31 "DevOps for backend engineers" is fully written by ~28:20, twelve minutes before its own chapter starts. For most of the video's runtime the board itself is static and the camera view simply **scrolls down** to keep the currently-narrated item in frame — the list is not erased or reorganized at any point. Only in the final ~10 seconds does the presenter zoom out (to 10%) to show a wide, small-text view of the finished list before the video ends.

Because of this, the images below are not independent *slides* — they are overlapping snapshots of one continuously-growing document, chosen so that every one of the 31 items appears fully legible in at least one image. Where an item is cut off at the top/bottom edge of a captured frame, it is captured in full in an adjacent image instead.

Full verbatim transcript with a list of ASR (auto-caption) quirks is in `transcript.md`. Only text inside quotation marks below is verbatim transcript text; everything else is paraphrase/summary.

![Title card: "Backend from first principles" heading on an otherwise blank whiteboard, presenter webcam bottom-right](images/01_title_card.jpg)
*[0:05] Title card — the whiteboard before any roadmap items are written. Presenter is mid-introduction, talking to camera.*

---

## [0:00 – 2:22] Roadmap intro

The presenter opens by scoping *backend engineering* and motivating why this roadmap series exists.

- Defines the scope: "backend engineering is a very wide scope" and "when I say backend engineering it is much more than building a set of crud apis" — it is about building systems that are reliable, scalable, fault-tolerant, maintainable, and efficient (an ASR mishearing renders this as "fall tolerant" in the auto-captions).
- Problem #1 — too many resources, no map: if someone starts learning backend development today there are, per the transcript, "at least 1,00" resources (likely garbled; the intended number is unclear from ASR, plausibly "100" or more), but no way to know what to prioritize or how the different concepts fit into a bigger picture. This is why, in the presenter's view, "it takes people years to get their head around a lot of these Concepts and principles" — because people typically start with a narrow scope of training (a college course, a bootcamp, or a single online course) and then build on that ad hoc, through trial and error and help from other developers, over years.
- Presenter's own background: describes himself as a backend engineer who faced this exact struggle early on — constantly searching for resources, learning from other developers, reading "a lot of books on backend development" and studying hundreds of open-source codebases to see how the industry actually builds systems. Calls this a very time-consuming procedure (the auto-captions render this as "timec consuming").
- Problem #2 — framework tunnel vision: many people learn backend development through the lens of one specific language or framework — examples given: **Express**, **Spring Boot**, **Ruby on Rails**. The risk: you start seeing every problem through that ecosystem's lens, creating blind spots. Worked example: someone who has used Ruby on Rails for years, whose company then decides to migrate to **Golang** for performance reasons — "how much of your knowledge can you transfer if you don't understand the underlying systems"?
- The proposed fix: a "comprehensive list of videos" based on **foundational, language-agnostic concepts** of backend systems, drawn from books the presenter has read and open-source codebases studied over the years.
- Sets up the very first topic: the series will start with a high-level look at how backend systems work behind the scenes — specifically how a request from a browser flows through the network, firewalls, and the internet, how it is routed to a backend server ("situated in a remote AWS server"), how that server responds, and what the response looks like — to build intuition for how client and server communicate.

---

## [2:22 – 2:51] Item 1 — A high-level understanding

Continues directly from the intro's setup: this section of the eventual series will give "a pretty vivid idea of how systems communicate" — tracing a request from the browser, across network hops and firewalls, over the internet, to a backend server (the example given is one hosted on a remote AWS server), and back again as a response.

![Whiteboard showing "Backend from first principles" title and roadmap items 1–4 (A high level understanding, HTTP protocol, Routing, Serialisation & deserialisation) being written in sequence, each in a different ink color](images/02_genesis_items1-2.jpg)
*[2:26] The roadmap sketch taking shape: items ① "A high level understanding" through ④ "Serialisation & deserialisation" are all complete; item ⑤ "Authentication & Authorisation" is just starting to appear at the very bottom edge.*

---

## [2:51 – 4:25] Item 2 — HTTP protocol

The single densest topic list in the whole video — this chapter alone covers roughly a dozen HTTP sub-topics in under 100 seconds of narration.

- What role HTTP plays and how communication is established through it; what raw HTTP messages look like.
- **HTTP headers**: their role, and the different categories — request headers, representation headers, general headers, and security headers.
- **HTTP methods**: GET, POST, PUT, DELETE — when to use each, their semantics, and the principles behind them.
- **CORS** ("cost flow" in the ASR transcript — corrected to CORS): what it is and how it works; the difference between a **simple request** and a **pre-flight request**, including what a pre-flight request looks like as it travels from browser → server → browser.
- **HTTP responses**: their structure, the different status codes a server can return, when to return which code, and the most commonly used HTTP status codes.
- **HTTP caching**: different caching techniques using HTTP — **ETags**, **max-age headers**.
- Differences between **HTTP/1.1**, **HTTP/2.0**, and **HTTP/3.0**.
- **Content negotiation** between client and server using different headers.
- How **persistent connections** work in HTTP.
- **HTTP compression**: different techniques — **gzip**, **deflate**, and **Brotli** ("BR") — and which is most commonly used.
- The security side: **SSL**, **TLS**, and **HTTPS**.

---

## [4:25 – 5:04] Item 3 — Routing

- How routing maps URLs to server-side logic, and the connection between routing and HTTP methods.
- Components of a route: **path parameters** and **query parameters**.
- Types of routes: **static routes**, **dynamic routes**, **nested/hierarchical routes**, **catch-all/wildcard routes**, and **regular-expression-based routes**.
- **API versioning** using HTTP: different versioning techniques; the best way to deprecate an endpoint; industry best practices around deprecation.
- Benefits of **route grouping** — helps with versioning, permissions, and sharing middleware across a group of routes.
- How to **secure routes**.
- How to **optimize route-matching performance**.

---

## [5:04 – 7:13] Item 4 — Serialisation and deserialisation

- Definition: before sending data over the network, the server translates it into a particular wire format (**serialization**); after receiving data from a client, the server translates that format back into its own native in-memory representation (**deserialization**). This is framed as enabling an "interoperability standard".
- Formats: **text-based formats** (JSON, XML) vs. **binary formats** (Protobuf, transcribed as "prot off"/"protuff"). Performance differences between the two, and when to use which.
- How different programming languages implement serialization/deserialization.
- Deep look at **JSON** as the popular text-based format: its structure; data types — strings, numbers, booleans, arrays, objects; how nested objects and collections are serialized; how deserialization into native data structures works per language — e.g. a **Python dictionary**, a **Go struct**, or a **JavaScript object**.
- Common JSON pitfalls: handling missing or extra fields, dealing with null values, date-serialization issues, and time-zone issues; how to implement custom serialization logic before sending/serializing data to JSON.
- Error handling in (de)serialization: invalid data, data-conversion errors, unknown fields.
- Security angle: injection attacks; why validation must happen *before* deserialization; validating **JSON Schemas** before processing data.
- Performance angle: reducing serialized payload size via compression and by eliminating unnecessary fields; serialization performance comparison between text-based and binary formats (JSON vs. Protobuf); the core trade-off — text-based formats are human-readable (you can eyeball the payload) but binary formats are faster, and "that is a valid trade-off" depending on the use case.

![Whiteboard showing "Backend from first principles" title and roadmap items 1–5 fully written (A high level understanding, HTTP protocol, Routing, Serialisation & deserialisation, Authentication & Authorisation), item 6 (Validation & transformation) just starting underneath](images/03_items1-5.jpg)
*[3:30] Board state at 3:30 — items ①–⑤ (through "Authentication & Authorisation") are all complete under the title heading; item ⑥ "Validation & transformation" is just starting to appear at the very bottom edge — already running well ahead of the narration, which is still on item 2, HTTP protocol, at this point.*

---

## [7:13 – 8:45] Item 5 — Authentication and authorisation

- Why authentication/authorization is used at all.
- Types of authentication: **stateful** vs. **stateless**; **basic authentication**; **token authentication**.
- **Sessions**, **JWTs**, **cookies**.
- Deep dive planned on the **OAuth protocol** and **OpenID Connect**.
- How **API keys** work; how **multi-factor authentication** works.
- **Salting**, **hashing**, and other cryptographic techniques used in authorization.
- Access-control models — transcript renders this as "aack rback reback", almost certainly garbled shorthand for **ACL / RBAC / ABAC**-style access control approaches.
- Security best practices: **securing cookies**; avoiding **CSRF**, **XSS**, and **MITM (man-in-the-middle)** attacks; **audit logging** — recording authentication/authorization events for audits and for monitoring failed login attempts, privilege escalation, and access to sensitive resources.
- **Obfuscating** authentication-related error messages to prevent leaking information to attackers through overly detailed error text.
- Handling edge cases: keeping responses **consistent across different failure modes**; **rate limiting** and **account lockout**.
- Avoiding **timing attacks**: worked example — an attacker can exploit small time differences between error responses to infer whether a credential is valid. "An error for a wrong password might take longer than an error for a valid username" because checking a password involves some hashing/cryptographic work that takes measurable time, so an attacker could in principle detect that timing difference and try to guess passwords — "even though that's very difficult", the presenter stresses you still don't want to leave any security holes (rendered "security Halls" in the auto-captions).

---

## [8:45 – 12:03] Item 6 — Validation and transformation

The second-longest chapter in the video (~3.25 minutes), covering both validation and transformation in depth.

**Validation — types:**
- **Syntactic validation** — e.g. checking whether a string is a valid email, a valid phone number, or a valid date format.
- **Semantic validation** — e.g. a date of birth cannot be in the future, or "the age of a person should be between one and 120".
- **Type validation** — checking that input values match expected types: string, integer, array, object.

**Validation — practice:**
- Difference between **client-side** and **server-side** validation, and why server-side validation matters even when client-side validation already exists: client-side validation improves UX with instant feedback, but server-side validation is "the true security implementation because that is the gateway to your business logic".
- Importance of **failing fast** — reduce unnecessary processing by returning early.
- Keeping **consistency** between front-end and backend validation rules.

**Transformation:**
- **Type casting** — e.g. converting a string to a number or vice versa, because query parameters and path parameters always arrive as strings even when, say, an ID field is expected to be numeric.
- **Date-format handling** — the front end might send a different date format than expected, or the backend might expect a Unix timestamp instead.
- **Normalization** — e.g. lower-casing an email address, trimming whitespace from a string, or adding a country code to a phone number.
- **Sanitization** for security — e.g. sanitizing a user-submitted string to prevent SQL injection.

**Complex validation logic:**
- **Relationship-based validation** — e.g. a form with "password" and "confirm password" fields must check the two strings match.
- **Conditional validation** — e.g. a form has a "partner name" field and a "married" boolean field; "partner name" is only required if "married" is true.
- **Chain validation** — e.g. converting a string to lowercase, then removing special characters, then checking its length, as a pipeline of steps.

**Error handling in validation:**
- Sending meaningful error messages to the front end so users can fix their input.
- **Aggregating** all validation errors into one response for client-side display.
- **Obfuscating** error messages for security — e.g. returning "invalid credentials" instead of "invalid password", to avoid leaking which specific field was wrong.
- Gracefully handling failed transformations (e.g. invalid JSON, a failed date conversion) and communicating that to the user in a meaningful way.
- Performance trade-offs of validation, and optimizing by returning early and avoiding redundant validation passes.

---

## [12:03 – 14:03] Item 7 — Middlewares

- What a middleware is, when to use one, and common use cases.
- The role of middleware in the request cycle: **pre-request** middleware vs. **post-response** middleware.
- The flow of middleware execution: **chaining** — each middleware runs in sequence and passes control to the next until the request reaches its final handler.
- How to **order** middlewares appropriately — worked example order given: log the request → check whether the user is authenticated → run validation → do route handling → do error handling. As the presenter puts it, "this order matters in middleware flow".
- How the **`next`** function works, and how a middleware can exit/short-circuit the pipeline early — e.g. handling a 404 directly instead of passing control further down the chain.
- Common categories of middleware:
  - **Security middleware** — adds headers like `X-Content-Type(-Options)`, `Strict-Transport-Security`, `Content-Security-Policy`.
  - **CORS middleware** — adds appropriate CORS headers to every request/response.
  - **CSRF-prevention middleware**.
  - **Rate-limiting middleware**.
  - **Authentication middleware** — reuses route-protection logic across the app.
  - **Logging/monitoring middleware** — request logging or structured logging for observability and easier production debugging.
  - **Error-handling middleware** — catches and formats application-level errors for consistent API responses.
  - **Compression/performance middleware** — compresses response bodies to reduce payload size.
  - **Data-parsing middleware** — parses incoming JSON bodies, URL-encoded forms, and file uploads, including multipart form data.
- Performance/scalability practices: keep middlewares lightweight and efficient; apply them in the correct order; be aware that **middleware order affects both performance and security**.

---

## [14:03 – 15:28] Item 8 — Request context

- Definition: metadata passed through an application's middlewares, controllers, and services — a kind of request-scoped state (the auto-captions render this as "coped"), valid only for the lifetime of that one request.
- Sub-topics planned: the life cycle of a request; maintaining state for the duration of a request; sharing data across layers of the application without introducing coupling; how context provides a temporary, request-scoped state.
- Components of a request context:
  - **Request metadata** — HTTP method, URL, headers, query parameters, body.
  - **Session/user information** — e.g. an authentication middleware fetches the user's info and injects it into the request context so it's available for the rest of that request's lifetime.
  - **Tracking/logging information** — unique request IDs, trace IDs.
  - **Request-specific data** — custom data injected during the request life cycle, e.g. caching data or permission checks.
- Use cases: authentication, rate limiting, tracing, logging.
- The connection between middlewares and request contexts.
- Types of timeouts: **request timeouts**, **custom timeouts**, and **cancellation signals**.
- Best practices: keep context lightweight to avoid memory overhead; ensure context data is cleaned up after the request life cycle to prevent memory leaks; avoid tightly coupling components through context, and avoid over-relying on context as a general-purpose data-passing mechanism.

![Whiteboard showing roadmap items 5–10 (Authentication & Authorisation, Validation & transformation, Middlewares, Request content, Handlers on Controllers, CRUD deep dive) in full, each numbered and color-coded](images/04_items5-10.jpg)
*[13:00] Board state around minute 13 — items ⑤–⑩ are all fully written (item 8 is labeled "Request content" on the board, a shorthand/typo for "Request context"), well ahead of the narration, which is only on item 7 (Middlewares, chapter 12:03–14:03) at this point.*

---

## [15:28 – 15:45] Item 9 — Handlers, controllers and services

Very short chapter (~17 seconds of narration):

- The **MVC pattern**, and what handlers, controllers, and services each are responsible for.
- Reducing boilerplate/duplicate code using middleware.
- **Centralized error handling** in handlers, and keeping success/error message formats consistent across controllers.

---

## [15:45 – 16:33] Item 10 — CRUD deepdive

- How CRUD operations map onto HTTP methods, with typical status codes:
  - **POST** → creation/submission; typically returns **201 Created**, or **400** for a bad request.
  - **GET** → fetching a list of resources, or a single resource.
  - **PUT** and **PATCH** → updating resources.
  - **DELETE** → deleting resources.
- How to implement **pagination**; how to implement a **search API**; how to do **sorting** and **filtering**.
- Best practices: strict validation, consistent response formatting, limiting payload size, redacting sensitive fields, proper error handling, and authentication/authorization.

![Whiteboard showing roadmap items 8–12 in full (Request content, Handlers on Controllers, CRUD deep dive, REST Best practices, Databases), item 13 partially visible at the bottom](images/05_items8-13.jpg)
*[16:00] Board state around minute 16 — items ⑧–⑫ fully legible; item ⑬ "Business logic layer (BLL)" is just starting to appear at the bottom edge.*

---

## [16:33 – 17:08] Item 11 — RESTful architecture and best practices

- The principle of designing APIs around **resources**, and sticking to HTTP semantics and best practices.
- Best practices for **filtering** and **pagination**.
- Types of API versioning: **URI versioning**, **header versioning**, **query-string versioning**, **media-type versioning**.
- Designing APIs with an **OpenAPI spec** in mind.
- **Content negotiation**; capturing exceptions and returning meaningful messages.
- Supporting client-side caching via **ETags**.
- Optimizing large requests and responses.

---

## [17:08 – 17:44] Item 12 — Databases

- **Relational vs. non-relational** databases: the differences, and when to use each.
- Theory: **ACID** properties, the **CAP theorem**.
- Basic **querying and joins**.
- Database design best practices: **schema design**, **indexing**.
- Optimization methods: **query optimization**, **caching**, **connection pooling**.
- Data integrity: **constraints and validations**, **transactions and concurrency**.
- How **ORMs** work; whether to use one at all, and the trade-offs involved.
- **Database migrations**.

---

## [17:44 – 18:51] Item 13 — Business logic layer (BLL)

- The role of the BLL, situated within the layered structure of a request cycle:
  - **Presentation layer** — validation, routing, middlewares, and handlers/controllers all fall here, because they deal directly with the user's inbound/outbound data.
  - **Business logic layer (BLL)** — the middle layer, dealing with the application's core business logic.
  - **Data access layer** — deals with the database (querying, inserting, deleting); the BLL uses the data access layer behind the scenes.
- Design principles referenced: **separation of concerns**, **single responsibility**, **open/closed principle**, **dependency inversion**.
- Components of a BLL: **services**; **domain models** (representing core entities such as a user or an order); business rules (the transcript has "business tools" here — likely a mis-transcription); **business validation logic**.
- Service-layer design best practices.
- How to handle errors properly and **propagate them from the service layer up to the presentation layer**.

![Whiteboard showing roadmap items 10–14 in full (CRUD deep dive, REST Best practices, Databases, Business logic layer (BLL), Caching), item 15 just starting at the bottom](images/06_items10-14.jpg)
*[17:30] Board state around 17:30 — items ⑩–⑭ fully legible, matching the Databases/BLL narration exactly at this point in the video.*

---

## [18:51 – 20:04] Item 14 — Caching

- Why caching is needed, and how it differs from database persistence.
- Types of caching: **memory caching**, **browser caching**, **database caching**; the need for both **client-side** and **server-side** caching.
- Caching strategies: **cache-aside**, **write-through**, **write-behind/write-back**, **read-through**.
- Cache eviction strategies: **LRU**, **LFU**, **TTL**, **FIFO**.
- The need for **cache invalidation**: **manual invalidation**, **TTL-based invalidation**, **event-based invalidation**.
- Levels of caching: **L1 (in-memory)**, **L2 (network/distributed)**, and **hierarchical caching**, which combines both — frequently-used data sits in a fast, small L1 cache, while less-frequently-used data sits in a slower, larger L2 cache.
- Caching for web apps: caching **static assets**, caching **API responses** via headers.
- Caching with databases: **query caching**, e.g. storing the results of heavy joins in **Redis**.
- **Cache hit / cache miss ratio** and how to optimize it.

---

## [20:04 – 20:19] Item 15 — Transactional emails

Very short chapter (~15 seconds):

- Use cases for transactional emails.
- The **anatomy** of a transactional email: subject, preheader, body header, main content, CTA, footer.
- How to **personalize** emails using dynamic parameters.

---

## [20:19 – 21:35] Item 16 — Task queuing and scheduling

- Common use cases for queuing: sending emails, processing image files, third-party API integration (e.g. payment processing or webhooks), and offloading heavy computation such as **batch processing**. Worked example: a user clicks a button to "clear all my data" — clearing that data requires running many different queries across many tables, which takes time; instead of blocking the request, the server returns a response instantly and triggers a background job by pushing a task onto the task queue.
- Common use cases for **scheduling**: running database backups, recurring notifications and reminders, data synchronization, and maintenance tasks like clearing logs or caches.
- Components of a task queue system: **producer**, **queue**, **consumer**, **broker**, **backend**.
- Task dependency flows: **chain dependency**, and **parent–child relationships**.
- **Task groups** — executing multiple tasks concurrently and waiting for all of them to finish together.
- How to handle errors and implement **retries** in task queues.
- **Task prioritization** and **rate limiting** — e.g. giving payment-processing tasks priority over notification-sending tasks.

---

## [21:35 – 22:33] Item 17 — Elasticsearch

- Why use Elasticsearch, and how it works behind the scenes.
- Core techniques: **inverted index**, **term frequency / inverse document frequency**, **segments and shards**.
- Use cases: a **type-ahead** experience, **log analytics**, and **social-media-style full-text search** (across user profiles, posts, comments).
- Creating and managing **indexes**.
- Searching and querying: basic search, full-text search, **relevance scoring**.
- Optimizing search performance: choosing between **text vs. keyword fields**, understanding **analyzers**, **boosting**, and **pagination**.
- Advanced search patterns: **filtering**, **aggregation**, **fuzzy search**.
- **Kibana** — how it works, and using Elasticsearch in a more user-friendly way through it.
- Best practices: defining field mappings explicitly, optimizing the number of shards, indexing data in batches, and avoiding wildcard queries.

![Whiteboard showing roadmap items 14–19 in full (Caching, Transactional Emails, Task queuing & scheduling, Elasticsearch, Error handling, Config management), item 20 just starting at the bottom](images/07_items14-19.jpg)
*[22:14] Board state around 22:14 — items ⑭–⑲ fully legible; item ⑳ "Logging, monitoring & observability" is just beginning to appear at the very bottom edge.*

---

## [22:33 – 23:16] Item 18 — Error handling

- Types of errors: **syntax errors**, **runtime errors**, **logical errors**.
- Error-handling strategies: **fail-safe**, **fail-fast**, **graceful degradation**, and **prevention** of errors in the first place.
- Practices: catch errors early, don't swallow them, use **custom error types**, fail gracefully, log errors, and use **stack traces**.
- How **global error handlers** work.
- Handling user-facing errors appropriately — friendly error messages and actionable feedback.
- The importance of **monitoring and logging** as part of error handling.
- Tools mentioned: **Sentry**, the **ELK stack**.
- Error alerting: **email-based alerts**, **Slack-based alerts**.

---

## [23:16 – 24:07] Item 19 — Config management

- What config management is, and how it decouples environment-specific settings from application logic (helping with flexibility).
- Use cases: supporting different environments; safely managing sensitive data such as **API keys**, **database passwords**, and **private certificates**; dynamically enabling/disabling features without changing the codebase (i.e., **feature flags**).
- Types of config: **static configs** (e.g. DB credentials, API endpoints), **dynamic configs** (e.g. feature flags, rate limits), and **sensitive configs** (credentials, tokens, secrets).
- Sources of config: **`.env` files**, **JSON**, **YAML**.
- Trade-offs between **environment variables**, **command-line flags**, and **static config files**.

![Whiteboard showing roadmap items 18–23 in full (Error handling, Config management, Logging/monitoring/observability, Graceful shutdown, Security, Scaling & Performance), item 24 just starting at the bottom](images/08_items18-23.jpg)
*[24:11] Board state around 24:11 — items ⑱–㉓ fully legible, item ㉔ "Concurrency & parallelism" just beginning at the very bottom edge.*

---

## [24:07 – 25:13] Item 20 — Logging, monitoring and observability

- Distinguishing **logging**, **tracing**, **monitoring**, and **observability**.
- Types of logging: **system logging**, **application logging**, **access logging**, **security logging**.
- Log levels: **debug**, **info**, **warn**, **error**, **fatal**.
- **Structured** vs. **unstructured** logging.
- Logging best practices: **centralized logging**, **log rotation and retention**, keeping logs **contextual and meaningful**, and avoiding logging sensitive data such as passwords and API keys.
- Types of monitoring: **infrastructure monitoring**, **application performance monitoring (APM)**, **uptime monitoring**.
- Tools mentioned: **Prometheus**, **Grafana**.
- Managing alerts/notifications: defining thresholds, creating alerts, and avoiding **alert fatigue** by only creating actionable, meaningful, necessary alerts.
- **Observability's three pillars**: **logs**, **metrics**, **traces** — plus best practices, and the security/compliance side of log management.

---

## [25:13 – 25:50] Item 21 — Graceful shutdown

- Why graceful shutdown matters, and how it works behind the scenes.
- Use cases: server restarts, scaling events in cloud environments, microservices, and long-running jobs.
- Mechanism: **signal handling** — the transcript renders this as "sigor signant and sill signals", almost certainly referring to **SIGTERM**, **SIGINT**, and **SIGKILL**.
- The steps of a graceful shutdown, in order: **capture the signal** → **stop accepting new requests** → **complete in-flight requests** → **close external resources** (database connections, open files, etc.) → **terminate the app**.

---

## [25:50 – 26:23] Item 22 — Security

- The different aspects of security in a backend codebase.
- Attacks to defend against: **SQL injection**, **NoSQL injection**, **XSS**, **CSRF**, **broken authentication**, **insecure deserialization**.
- Principles of secure software design: **least privilege**, **defense in depth**, **fail-secure defaults**, **separation of duties**, **security by design**.
- The importance of **input validation and sanitization**, **rate limiting**, **Content Security Policy**, **CORS**, and **same-site cookies**.
- The importance of **monitoring security events**.

---

## [26:23 – 27:36] Item 23 — Scaling and performance

- Performance metrics: **response time**, **resource utilization**, and identifying **bottlenecks**.
- Caching and database optimization: avoiding **N+1 query problems**, ensuring proper use of **joins**, using **lazy loading** where appropriate.
- Using **database indexes** to speed up reads on frequently-queried fields — e.g. indexing foreign keys or search fields.
- Processing data **in batches** to reduce database load and improve performance on large datasets.
- Avoiding **memory leaks**: closing file handles and database connections, cleaning up after long-running processes.
- Minimizing **network overhead**: reducing payload size, using compression.
- **Performance testing and profiling**.
- Best practices for writing performant code: focus first on writing **clear and maintainable code** without premature optimization; write **modular code** so individual components can be optimized without touching the rest of the system; make sure the system **degrades gracefully** (rather than crashing) if a particular resource becomes unavailable under load; **offload non-critical tasks** — e.g. sending emails or logging — to background processes or task queues, to free up resources for more critical operations.

![Whiteboard showing roadmap items 21–27 (Graceful shutdown, Security, Scaling & Performance, Concurrency & parallelism, Object storage & large files, Real-time backend systems, Testing & code quality), items 21 and 27 partially cut at the top/bottom edges](images/09_items21-27.jpg)
*[27:04] Board state at 27:04 — items ㉒–㉖ (Security through Real-time backend systems) fully legible in the middle of the frame, spanning exactly the Security/Scaling/Concurrency/Object-storage/Real-time cluster of chapters.*

---

## [27:36 – 27:47] Item 24 — Concurrency and parallelism

Extremely short chapter (~11 seconds):

- The difference between **concurrency** and **parallelism**.
- How concurrency helps with **I/O-bound** tasks, and how parallelism helps with **CPU-bound** tasks.

---

## [27:47 – 27:59] Item 25 — Object storage and large files

Extremely short chapter (~12 seconds):

- Common use cases for object storage, e.g. **AWS S3**.
- Managing large files with **chunking** and **streaming**.
- **Multipart file uploads**.

---

## [27:59 – 28:06] Item 26 — Real-time backend systems

Extremely short chapter (~7 seconds):

- **WebSockets**, **server-sent events**, and **pub/sub architecture**.

---

## [28:06 – 28:50] Item 27 — Testing and code quality

- Types of testing: **unit testing**, **integration testing**, **end-to-end testing**, **functional testing**, **regression testing**, **performance testing**, **load and stress testing**, **user acceptance testing**, **security testing**.
- **Test-driven development (TDD)**.
- Automating tests in **CI/CD** environments.
- Managing code quality with external **linting and formatting** tools.
- Quality/coverage metrics:
  - **Cyclomatic complexity** — "measures complexity of a function by counting the number of possible paths through the code".
  - **Maintainability index** — "quantifies how easy it is to maintain a code based on the complexity lines of code and other factors" (sic; i.e., how easy a *codebase* is to maintain, based on its complexity, lines of code, and other factors).

![Whiteboard showing roadmap items 24–28 in full (Concurrency & parallelism, Object storage & large files, Real-time backend systems, Testing & code quality, 12 factor app principles)](images/10_items24-28.jpg)
*[27:59] Board state around 27:59 — items ㉔–㉘ all cleanly legible in one frame, with no cut-off items on either edge.*

---

## [28:50 – 28:55] Item 28 — 12 factor app

The shortest chapter in the video (~5 seconds of narration) — the presenter only names the topic without elaborating on any of its actual principles in this video: "then we'll take a look at a very interesting set of principles which is called 12 Factor app". (Presumably expanded in a dedicated future video in the series.)

---

## [28:55 – 29:58] Item 29 — OpenAPI standards

- Why these standards matter, and why to stick to them; their benefits.
- Use cases: **documentation**, **automation**, and the surrounding tooling ecosystem — **Swagger**, **Postman**, and a third tool the transcript renders as "Corden"/"Cen" (unclear from ASR which specific tool is meant — possibly Redocly or a similar OpenAPI documentation tool).
- History: the **Swagger → OpenAPI** transition, and which versions are currently active.
- Key concepts of an OpenAPI document: **API paths**, **request/response definitions**, **parameters**, **schemas**.
- Structure of an OpenAPI document: **metadata**, **paths**, **components**, **security definitions**, **responses**.
- New features in **OpenAPI 3.0** and **3.1**.
- Tooling: **Swagger UI**, **Postman**, and the same third tool referenced above.
- Best practices: avoiding duplication, sticking to standards.
- **API-First Development** — defining the OpenAPI spec first, then building the APIs to match it.

---

## [29:58 – 30:39] Item 30 — Webhooks

- Use cases: sending notifications, third-party integrations.
- **API vs. webhook**, for the same use case: an API-based approach might require **polling** (client-initiated), whereas a webhook **pushes** data (server-initiated).
- Key components of a webhook: the **webhook URL**, **event triggers**, **payload**, **HTTP method**, and **response handling**.
- Best practices: **webhook signature verification**, using **HTTPS**, returning a **quick response**, implementing **retry logic**, and **logging**.
- How to test webhooks locally using **ngrok** (transcribed "enro").
- Real-world examples cited: **Stripe** payment processing, **GitHub** webhooks, **Slack**, **Discord**, and **Twilio** (transcribed "TWU").

![Whiteboard showing roadmap items 28–31 in full and complete (12 factor app principles, OpenAPI standard, Webhooks, DevOps for backend engineers) — the last item on the list](images/11_items28-31.jpg)
*[29:06] Board state at 29:06 — the final four items (㉘–㉛) are all fully written; this is the last new-content state of the board before the closing narration and the final zoom-out.*

---

## [30:39 – 31:24] Item 31 — DevOps for backend engineers

- Core concepts: **continuous integration (CI)**, **continuous delivery**, **continuous deployment (CD)**.
- DevOps practices: **infrastructure as code**, **config management**, **version control**.
- Tooling: creating containers with **Docker**, orchestrating containers with **Kubernetes**, and **CI/CD pipelines**.
- Scaling a service: **horizontal scaling** vs. **vertical scaling**.
- Deployment strategies: what the transcript renders as "red green deployment" (almost certainly **blue-green deployment**, an ASR mis-hearing), plus **rolling deployment** and others ("Etc").
- Closing line of the video, quoted verbatim: "and that's about it this is all the concepts that we are going to cover in the next 30 or 40 videos so stay tuned".

![Whiteboard zoomed out to roughly 10% scale, showing the whole finished roadmap list from item 8 downward in small handwriting, presenter webcam bottom-right](images/12_final_overview.jpg)
*[31:20] The closing shot: presenter zooms the canvas out to show the whole finished roadmap in one view. Because the camera was not re-centered after zooming, items ①–⑦ scroll just off the top edge of this final frame — they are documented in full in the earlier images above (see items 03–06).*

---

## Key takeaways

- This video is **purely a table of contents** for the "Backend from first principles" series — it defines but does not teach any of the 31 topics in depth; each is expected to get its own dedicated video later in the series ("the next 30 or 40 videos").
- The presenter's core thesis: backend engineering is broader than building CRUD APIs — it's about reliability, scalability, fault tolerance, maintainability, and efficiency — and the series is deliberately **language- and framework-agnostic**, aimed at foundational/first-principles understanding so knowledge transfers across ecosystems (the Ruby on Rails → Golang example).
- The roadmap's 31 topics, in the exact order presented (numbers match the whiteboard and the video chapters): (1) High-level understanding, (2) HTTP protocol, (3) Routing, (4) Serialisation & deserialisation, (5) Authentication & authorisation, (6) Validation & transformation, (7) Middlewares, (8) Request context, (9) Handlers/controllers/services, (10) CRUD deepdive, (11) RESTful architecture & best practices, (12) Databases, (13) Business logic layer (BLL), (14) Caching, (15) Transactional emails, (16) Task queuing & scheduling, (17) Elasticsearch, (18) Error handling, (19) Config management, (20) Logging/monitoring/observability, (21) Graceful shutdown, (22) Security, (23) Scaling & performance, (24) Concurrency & parallelism, (25) Object storage & large files, (26) Real-time backend systems, (27) Testing & code quality, (28) 12 factor app, (29) OpenAPI standards, (30) Webhooks, (31) DevOps for backend engineers.
- The most information-dense chapters relative to their on-screen chapter length are **HTTP protocol** (2:51–4:25, ~1.5 min covering roughly a dozen sub-topics) and **Validation and transformation** (8:45–12:03, ~3.25 min, the longest chapter in the video).
- Several chapters are extremely short, essentially just a name-drop with no elaboration in this video: **12 factor app** (~5s), **Real-time backend systems** (~7s), **Concurrency and parallelism** (~11s), and **Object storage and large files** (~12s) — these are flagged here as deliberately thin in *this* video, not omissions in these notes.
- Recurring cross-cutting themes across many chapters: **security** (mentioned inside auth, validation, middleware, error handling, and the dedicated security chapter), **performance/optimization** (caching, indexing, compression, batching — echoed across routing, serialization, caching, scaling), and **observability** (logging, monitoring, tracing, error handling, alerting).
- Concrete named tools/technologies mentioned across the talk: Express, Spring Boot, Ruby on Rails, Golang, JSON, XML, Protobuf, Python, JavaScript, OAuth, OpenID Connect, JWT, Elasticsearch, Kibana, Redis, Sentry, ELK stack, Prometheus, Grafana, AWS (S3, and a "remote AWS server" in the intro), Docker, Kubernetes, Swagger, OpenAPI, Postman, ngrok, Stripe, GitHub, Slack, Discord, Twilio.

---

*Method: transcript, chapters, description, and storyboard sprite sheets fetched via `yt_fetch.py` (yt-dlp + json3 captions). Video downloaded locally at 1080p60 (format 299) via yt-dlp behind a corporate TLS-intercepting proxy (CA bundle built from the macOS keychain); all 12 frames extracted at native 1920×1080 with `frame_tools.py` using PyAV, at hand-picked timestamps chosen after probing the video every 1–2 minutes to map exactly which of the 31 roadmap items were legible and uncut at each point in the continuously-scrolling whiteboard. No compositing/median-occlusion was needed — the presenter's webcam PiP never overlaps the board text.*
