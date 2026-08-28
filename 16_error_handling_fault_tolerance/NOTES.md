# 16. Error Handling and Building Fault Tolerant Systems

**Channel/Speaker:** Sriniously
**Video:** [16. Error Handling and Building Fault Tolerant Systems](https://www.youtube.com/watch?v=8NaM_9aKS24)
**Duration:** 69:25 (4165s)
**Uploaded:** 2025-07-09
**Playlist:** "Backend from first principles" (video 16 of 25)
**Format:** Talking-head webcam (small picture-in-picture, top-right) narrating over a live, continuously-scrolling digital whiteboard (Excalidraw-style infinite canvas) — no slides, no chapters, no code demos.

From the description: "No matter what kind of software you are creating, errors are something which you will encounter, no matter what. In this video I discuss different types of error you might encounter in a typical backend, different ways to prevent them and fix them." Discord community link: https://discord.gg/NXuybNcvVH. Tags: #backend #nodejs #golang #softwareengineering.

**Note on scope (stated explicitly by the speaker at 0:52–1:04):** "in this video there are no tools that I want to talk about. There are no frameworks, there are no examples, code snippets, nothing. It is a mindset." The entire video is conceptual/philosophical — there is no code, no live coding, no Q&A segment (a monologue lecture).

**Note on the whiteboard:** the presenter writes on an infinite canvas that continuously pans downward as new topics are added — earlier text scrolls out of view but is never erased. Several capture frames below therefore show a small strip of the previous topic's text cut off at the very top edge (canvas scroll) or partially hidden behind the app's own toolbar chrome; this is a source-video artifact, not a note-taking omission, and the substantive text in every capture is complete and legible.

---

## 1. Introduction — errors as a mindset [0:00 – 2:00]

The video opens with the framing that errors are not exceptional events to be eliminated but a normal, expected part of backend development. Key claim: "the question is not whether errors will happen but how you will handle them when they actually do."

The speaker lists the inevitable failure sources every backend engineer faces:
- Database queries "will sometimes fail"
- External APIs "will sometimes time out"
- Users "will sometimes send bad data which will break your APIs"
- Business logic "will hit unexpected edge cases sometimes"

He frames the required mindset as a **"fault tolerant mindset"** — being prepared for the worst, knowing how bad it can get, and knowing what to watch for, how to detect problems, and how to prevent them. He notes this mindset applies "whether it's a startup, whether it's a big enterprise or open-source repositories."

![Title card](images/01_title.jpg)
*[1:04] "Errors and how to handle them" — the video's own title written on the board, with "Backend" underlined below it as the series marker.*

---

## 2. Types of errors — Logic errors [2:00 – 5:24]

The board heading "Types of errors" introduces a taxonomy; the speaker works through five categories in order: logic errors, database errors, external service errors, input validation errors, and configuration errors.

![Types of errors / Logic errors heading](images/02_types_of_errors.jpg)
*[2:30] "Types of errors" heading with "① Logic errors" underlined below it — the first category introduced.*

### Logic errors (type 1)

Described as "the most common type" and, in the speaker's experience, "probably ... the most dangerous type because they don't crash your application as such but they just make it do the wrong thing." The code runs without crashing, but results are incorrect/unexpected.

**Worked example — e-commerce store:** a backend engineer at an e-commerce SaaS platform ships a bug where "this store ... accidentally applies a discount twice," which "gives customers negative shipping costs." The app does not crash, but the platform "is losing money ... on every single order because of this one logic issue." The dangerous part: "these errors can go unnoticed for weeks and even months while quietly causing problems" if nobody is monitoring them or users aren't reporting them, while the loss compounds "every single week."

**Common causes of logic errors**, per the board list and narration:
1. **Misunderstanding requirements** — e.g., a one-on-one discussion with a client/product manager where "some of the points came across a little confusing," the wrong requirements get noted down, implemented, shipped to production, and "with lack of testing it also went to the users and it started causing problems."
2. **Implementing algorithms incorrectly** — e.g., a complicated discount algorithm that varies by user behavior and past purchase history (issuing different discount codes/workflows); "one slight miscalculation" in that logic causes discount-related financial loss.
3. **Not thinking about edge cases** — e.g., failing to anticipate "a particular user activity, a particular user behavior in a payment workflow in a discount based workflow" that then causes an issue.

Severity note: when logic errors touch "payments or monies or ... security," they "can corrupt data and ... can produce wrong business results over time without getting detected."

![Logic errors — e-commerce example](images/03_logic_errors_ecommerce.jpg)
*[4:57] Full board state for logic errors: "E-Commerce" heading with the three cause bullets — "misunderstand requirements," "implement algorithms incorrectly," "don't think about edge con[ditions]."*

---

## 3. Database errors [5:24 – 10:51]

"Database errors can bring your entire system down since most backend apps ... rely heavily on their database." Range: from simple connection problems to complex issues like deadlocks and transaction problems. Four sub-types are covered: connection errors, constraint violations, query errors, and deadlocks.

### Connection errors
Happen "when your app cannot talk to your database." Symptoms: the backend "throws a couple of 500 errors and your front end just shows empty screen everywhere." Causes given:
- The network is down.
- "the database server is overloaded."
- Connection pool exhaustion — explained via the concept of **connection pooling**: the backend holds open TCP connections to the database ahead of time "so that it does not have to do the whole process of TCP handshake ... every time a new request comes." This is described as "an optimization to prevent ... TCP connection based setup costs," but a pooling setup can itself become a source of error (e.g., running out of pooled connections). When the database is down/erroring, "your whole platform your whole app cannot really function properly."

### Constraint violations
"You are trying to perform some kind of operation which breaks the database rules." Two concrete kinds:
1. **Unique constraint violation** — e.g., trying to create a user with an email that already exists; the database "throws a unique constraint error." If this isn't handled and formatted properly for the front end, "that error might bubble up to your ... main process and it might throw a 500 error to your front end" instead of a meaningful message.
2. **Foreign key violation** — worked example: a `customers` table and an `orders` table, where `orders` has a non-nullable `customer_id` foreign key referencing `customers`. Inserting an order row with a `customer_id` that doesn't exist in `customers` causes the database to reject the insert because it "cannot find a associated entry in the customer's table."

Root cause for constraint violations "usually lies in your validation layer" — not handling edge cases on the front end and back end. Advice: "make your validation layer stronger," while acknowledging some violations (like uniqueness) can never be fully prevented client-side ("only the database knows whether a new entry ... is unique or not") — so the real fix is proper **error formatting**: translate the raw DB error into a user-friendly message (e.g., "try a different email, this email already exists") rather than surfacing the raw error.

![Database errors — connection & constraint violation](images/04_database_errors_list.jpg)
*[7:37] "② Database errors" heading with "Connection errors" and "Constraint violation" listed underneath.*

![Foreign key violation diagram](images/05_fk_violation_diagram.jpg)
*[9:01] Diagram of the Customers → Orders relationship: an `Orders` box with `customer_id` pointing back to `Customers`, illustrating the foreign-key constraint; "Validation" heading beginning below it.*

### Query errors
"Happen when your SQL is malformed" — e.g., a typo causing a query to reference a table that doesn't exist (contrasted with a correct query like `select * from customers`). Also grouped here: queries that are "too complex" and time out.

### Deadlocks
"Particularly tricky" — occur "when multiple database operations are waiting for each other and they create kind of a circular dependency" (a "deadlock" — mis-transcribed as "dreadlock" in the ASR).

![Validation / Query errors](images/06_validation_query_errors.jpg)
*[10:51] "Validation — Query errors" with the example query `select * from customers;` below it, and the "External service errors" heading beginning to appear underneath.*

---

## 4. External service errors [10:51 – 17:24]

Modern (SaaS) backends depend on many external services: **payment processors**, **email providers**, **cloud/object storage** (named examples: **S3**, **Redis** — "radius" in the transcript), and **external auth providers** (named examples: **Auth0** — transcribed as "oz0ero"/"ozero," and **Clerk**). "Each one of these external dependencies is a point of failure that you don't really have any control over," and abandoning external dependencies isn't realistic ("you have to build a lot of systems from scratch ... that people have spent years of effort on"). The mindset: expect these services to fail and plan responses in advance.

### Reasons external services fail

1. **Network** — the backbone connecting to external services (via HTTP, TCP, WebSocket, etc.) is "the internet," which "is not really perfect." Named failure modes: **connection timeouts**, **DNS failures**, and **network partitions** (affected by routing).
2. **Authentication errors** — happen when providers like Clerk or Auth0 "reject request due to either because bad credentials[,] the username password is not correct[,] the email is not correct[,] or expired tokens or insufficient permissions." Side note on security: using an external auth service doesn't make your own backend automatically secure — "you still have your own back end[,] they are not standalone," and your own backend can still leak sensitive user information (e.g., in logs).
3. **Rate limiting** — external services (e.g., an AI provider via an OpenAI key, or an email service like **Resend**) implement rate limiting "so that ... users ... cannot abuse them" and to block "malicious users who send abnormal amount of request in a particular time frame." If your own platform's activity (or a logic bug) causes abnormal request volume, the provider's rate limiter triggers and you start receiving **HTTP 429** ("too many requests") responses.
   - **Mitigation — exponential backoff:** on a 429, wait (e.g., 1–2 minutes), retry; if still 429, double the wait (e.g., 2 → 4 minutes), and keep doubling until requests succeed. This doubling pattern is why it's called "exponential backoff."
4. **Service outages** — "the most inevitable" failure mode. Example given: a major cloud provider like **GCP** or a service of **AWS** has an incident and goes down, taking many of their clients down with them, causing public "chaos in the internet[,] in the Twitter." Outages happen either from unexpected incidents or planned maintenance. Backends must handle this gracefully via **fallbacks** — e.g., if a Redis service goes down, have "a second layer of backup" such as in-memory caching or a second Redis node — so that critical functionality (payments, order processing) isn't affected.

![External services — network & rate-limiting list](images/07_external_services_list.jpg)
*[15:00] Full external-service failure-mode list: "Connection timeouts," "DNS failures," "Network partitions," "Clerk / Auth0," "Rate limiting," "429."*

![Exponential backoff / service outage](images/08_exponential_backoff.jpg)
*[16:16] "Exponential Backoff" heading with "Service outage / going down" listed beneath it.*

---

## 5. Input validation errors [17:24 – 20:10]

"A famous one" — caused by users/consumers of the platform sending bad data that doesn't meet system requirements/rules. The validation layer that throws these errors is described as "our first line of defense against any kind of bad data or malicious inputs," detecting problems at the entry point of the backend.

The speaker points to a dedicated **validation video earlier in the same playlist** for a deeper treatment, then summarizes the rule categories:
1. **Format validation** — e.g., checking an email looks like a valid email, a phone number looks like a phone number, a date is a valid date. Advice: "be clear ... what exact format that we are expecting and ... only accept that format for the sake of security ... for the sake of fall[t] tolerance."
2. **Range validation** — numeric bounds (max too high / min too low), string length bounds (too long/too short), array size bounds — example given: "the array has at least three items" or "the array has more than 100 items."
3. **Required field validation** — checks whether a mandatory field for an operation is present; if missing, an error is thrown.

These typically produce an **HTTP 400** ("bad request") response. The speaker characterizes validation errors as "the easiest ones to expect and the easiest ones to handle" — contrasted explicitly with external-dependency errors ("which we don't really have any control over") and logic errors ("which are hard to detect") — "unlike the other kinds of errors ... validation errors are the easiest ones to handle." Recommendation: "make sure you have a very robust validation layer" regardless of backend type.

![Input validation errors — full list](images/09_input_validation_list.jpg)
*[19:35] "Input validation errors" with the three rule categories — "Format," "Range," "Required field validation" — and "400 - bad request" as the resulting response code.*

---

## 6. Configuration errors [20:10 – 24:13]

Configuration errors "can prevent your app from starting" (if that kind of startup check exists, "which you should have") and "can make your production environment behave unexpectedly." They typically surface when moving code between **development, staging, and production** environments.

**Worked example:** during development you add a new environment variable, e.g., an **OpenAI API key** (`OPENAI_API_KEY`), to your local `.env` file. A PR is raised and merged, but the variable is never added to the production environment-variable flow (manual process, or via a store like **AWS Parameter Store**). The deployment itself "went successful from this point" because nothing checked for it. Two possible outcomes:

1. **Best case — fail fast at startup:** if the app validates presence of all required env vars at boot, "your app fails to start." This interacts well with a **blue-green deployment** setup: because the new deployment never becomes healthy, "the previous deployment does not really stop," so the app in production is never actually down — only the new deploy fails.
2. **Worst case — fail during runtime:** if there's no startup validation, the broken deploy is not stopped, and the missing key only causes a failure later when a real user hits the specific API handler that needs it (e.g., an image-generation endpoint calling OpenAI). At that point the service "cannot find [the key] and it errors out and your users get a 500 error[,] fails during runtime" — explicitly called "the worst case scenario." Quote: "We always prefer to crash our app at the start ... as compared to [failing at runtime]."

The speaker flags that the **next video in the series** covers configuration management in depth (what to configure, where to store it, etc.); here the high-level takeaway is simply: validate all required configuration variables before the server starts.

![Configuration errors diagram](images/10_configuration_errors_diagram.jpg)
*[23:36] Full diagram: "Configuration errors" heading → `OPENAI_API_KEY -> .env` → two branches, "App fails to start" (preferred, blue) and "Fails during runtime" (worst case, red/pink).*

---

## 7. Prevention: proactive error detection [24:13 – 29:34]

Central thesis of the video, stated as the single most important strategy regardless of layer (front end, back end, or infrastructure): **"the best error handling starts before error happens."** Quote in full: "Finding errors before they spread. This is the best strategy ... Finding errors the moment they happen before they cause any actual damage ... is the best strategy any kind of system can have."

### Health checks
"Fundamental" — continuously monitor the system. Typical pattern: expose an HTTP endpoint such as `/health` or `/status` that returns a generic response. "The key thing is not the response it returns[,] the response code is important" — a **200** means running; a **400** or **500** means something is wrong. External tools/services can repeatedly ping this endpoint to confirm the service is "active" and "error-free." But a bare health check "only checks whether they are running or not" — not whether the service is actually doing its job correctly.

### Database health checks
Beyond connectivity, these should also test:
- **Query performance** — e.g., if queries that used to take "500 milliseconds" suddenly take "4 seconds or 5 seconds," that's a warning sign.
- **Data integrity.**
- Running "a representative query and checking the results[,] how much time it took and how much time it takes on average."

### External service health checks
Verify the service is not just reachable but functioning correctly:
- **Payment processors:** run periodic **test transactions** so that by the time a real user transacts, you already know (e.g.) "the last test transaction 5 minutes back was successful."
- **Email services:** send test messages to internal addresses to confirm delivery/connectivity.
- **Authentication services:** generate test tokens and validate them against the provider's validation endpoints to confirm the auth service is functional.

### Core functionality checks
Confirms configuration is properly loaded (tying back to §6): if required config is missing, "we are stopping at that point and showing a meaningful message so that whichever operator[, ]the [DevOps/ops] operator[,] the infrastructure operator[,] they can appropriately configure those variables and start the service again successfully." Also covers: default/necessary production caches being populated, and internal data structures (configuration, external-service state, etc.) being consistent.

All four checks together are termed **"proactive error detection"** — being prepared ahead of time with methodologies both to prevent failures and to fix them if they occur.

![Proactive health-check checklist](images/11_proactive_health_checklist.jpg)
*[28:35] Full checklist board: "The best error handling starts before error happens" heading, followed by `/health`, `/status`, "Databases," "External service," "Core functionality."*

---

## 8. Monitoring and observability [29:34 – 34:12]

Flagged as "a huge topic" that will get its own dedicated treatment — the speaker says "the next to next video in this series is going to be about logging[,] monitoring and observability," so this section stays high-level ("nothing concrete just a scope to touch base upon").

Core idea: monitoring should "detect errors quickly ... while they are happening and ... provide enough context for us to debug those errors." Specific advice given:

- **Don't just track error rates** — also monitor **performance metrics**, since performance degradation is often an early warning sign of failures to come ("one of the early telltale signs before a system is going to break is the performance implications").
- Monitoring setup should span **all error sources**: HTTP errors, database errors, external service failures, business logic errors.
- **Performance monitoring** should track: response times, resource usage, throughput.
- **Business metrics monitoring** should track things like a sudden drop in successful transactions — worked example: an e-commerce backend where the transaction success rate suddenly drops "even though the error rates are normal," which can still indicate "some kind of technical problem." Named example business metrics: transactions, successful authentications.
- **Logging** should use **structured formats** (e.g., **JSON logs**) that are easy to parse and can carry extra metadata, feeding into log-aggregation tools such as **Grafana** ("Graphana") and **Loki**, which let you build dashboards, search logs, and archive them in external storage.

![Monitoring/observability heading + philosophies intro](images/12_monitoring_handling_gracefully.jpg)
*[34:12] "Monitoring and observability" heading with the next section starting beneath it: "Handling errors gracefully" / "1. immediate error response."*

---

## 9. Error-handling philosophies [34:12 – 42:45]

Introduced as "some of the philosophies that have always helped me ... in the scenario of error handling or building robust systems," under the heading **"Handling errors gracefully."** Four numbered points.

### 1. Immediate error response
"Your immediate response ... determines whether it becomes a minor issue or a major failure," and the right strategy depends on error type/context:

- **Recoverable errors** — example: an email-sending workflow via an external service (e.g., **Resend**) fails. Since "sending an email is not something that has to happen under milliseconds," some delay is acceptable, so **retry mechanisms** or **exponential backoff** are a good fit — these "work well for network errors or temporary resources," e.g. running out of database connections in the pool. Caution: don't let retry/backoff logic itself "overwhelm already stressed systems" — it "should not add more stress to your system since your system is already under stress."
- **Non-recoverable errors** — the best strategy is **"containment and graceful degradation"**: switching to cached data, disabling non-essential features, providing alternative functionality/fallback, and generally containing the blast radius of the failure.

### 2. Error recovery strategies
Depends on error nature and functionality criticality.
- **Automatic recovery** can handle many errors without human intervention — e.g., a hung/non-responding service can simply be **restarted automatically**. Other automatic patterns: cleaning up corrupted caches, switching to backup systems. Caveat: design these carefully, since sometimes automated remediation "might make the problems worse" — treat it as "a trial and error based strategy," testing ahead of time to learn what recovery approach fits which service.
- **Manual recovery** is necessary for some services because it "requires human judgment and human decision making." For these, **document the process** so the whole team (including new hires) knows the workflow for an incident/failure, and **test the runbooks** so they're known to work and can be executed quickly under pressure — since fast decisions under stress drive user experience.
- **Data recovery strategies** — "data is the most important part in your application" (contrasted with code/services, which are "basically the code that is running[,] the services that are running") — the only truly tangible asset is the data itself (user data, transactions, orders, etc.), so **data integrity should be one of your number one priorities**. Concrete practices: taking backups at key moments, restoring from backups, and **replaying transaction logs** using specialized recovery tools.

### 3. Error propagation control
"Not all errors should be handled exactly the moment they occur" — sometimes an error needs to propagate to a higher level where there's more context (this is where the term **stack trace** applies). The propagation ("bubbling") must be intentional and controlled — to a designated primary/secondary process — otherwise it can spread to other services or crash the main service.

Mechanism: **exception handling** (JavaScript, Python: try/catch) or, in a language like **Go**, returning errors explicitly up the call chain. Either way, "exception handling hierarchies provide the structure for error propagation": catching lower-level exceptions, wrapping them with additional context, and bubbling them to higher-level exceptions — so there's enough business context to log properly, return a meaningful error to the front end, or trigger a recovery strategy. This overall bubbling pattern is also called **global error handling** (expanded in §11).

Related concept — **error boundaries**: "the last point where we stop the errors from propagating further," especially in service architecture, to prevent an error in one service from affecting others. Recommended practices: use separate processes, implement **timeouts** to protect service-level boundaries, and use **message queues** (named example: **RabbitMQ**) to decouple services asynchronously — "so that a bug in one service does not cause the failure of another service."

### 4. Global error handling — "the final safety net"
Called one of the speaker's "favorite error handling mechanisms" — a module that costs significant upfront setup time but afterward needs only "slight tweaks" or new conditions, making it a high-leverage one-time investment that "pays a lot ... [in] the immediate future." This concept is walked through in full in §11.

![Handling errors gracefully — full 4-point framework](images/13_error_handling_philosophies.jpg)
*[42:05] Complete numbered list: "Containment and graceful degradation," "2. Error recovery strategies," "3. Error propagation control," "4. Global error handling – final safety net."*

---

## 10. Global error handling walkthrough [42:45 – 60:09]

### Standard backend request pipeline
Recapped from earlier videos in the series: **routing layer → handler → service → repository**.
- The **routing layer** decides which handler serves a given request.
- The **handler** extracts/deserializes the payload, performs **validation** and **binding**, then calls a **service** method.
- The **service** method is "an orchestrator for different repository methods" — it may call one or more repository methods (example: a service that returns a user and all their posts calls two different repository methods: one for the user, one for the posts).
- The **repository** methods are "the leaf nodes in a backend function" — unit-level, scoped to one database operation each (example given: a `get user by id` repository method).

### Worked example: a book-management platform ("Goodreads"-style)
Endpoint: create a new book, with payload fields **name** (mandatory) and **description** (optional).

**Error scenario 1 — validation error:** a business rule caps the book name at **500 characters**; a user submits a name of roughly **700 characters**. The handler's validation layer rejects it before it reaches the service/repository layers.

**Error scenario 2 — database error:** the payload passes validation and reaches the repository layer's `insert new book` function, which runs an INSERT using SQL (database named as **Postgres** — "posgress" in the transcript). The insert fails with a **unique constraint violation** because a book with that exact name already exists in the `books` table.

### The global error handler pattern
Regardless of which layer produced the error (repository, service, or handler) or what kind it is, the pattern is to **bubble the error up to a global error handler middleware** that has visibility into every incoming request and outgoing response. Mechanically:
- In exception-based languages (JavaScript, Python): `throw` the error and `catch` it in the final middleware.
- In a language like Go: `return` the error up through repository → service → handler → middleware.

Each layer can throw its own error type — e.g., repository layer → database errors, service layer → internal errors, handler layer → validation errors — and "every single programming language" supports creating **custom error types** for this.

The global error handler middleware reads the error and, depending on its type, performs a different action and returns an appropriate response:

- **Validation error → HTTP 400.** Returns a structured error with `code: 400` and a `message` (or an array of form-field errors) describing what to fix — e.g., the book-name-too-long case above.
- **Unique constraint violation → HTTP 400.** Since the error stems from user-submitted data, the middleware returns `code: 400` with a message such as "book already exists" (rather than a raw database error).
- **"No rows" (row-not-found) database error → HTTP 404.** Worked example: a front-end route `/books/123` calls a back-end endpoint that runs `select * from books where id = 123`. If no book with that ID exists, the database driver throws a common relational-database error described generically as **"no rows"** ("most of the drivers ... especially in the relational database field has this particular common error which is no rows"). This bubbles to the global handler, which infers that a specifically-requested resource is missing and returns `code: 404` with a message like "the book with ID 123 does not exist."
- **Foreign key violation → HTTP 404.** Worked example: creating a book with a new **author ID** in the payload; the `books` table's `author_id` column is a foreign key into an `authors` table. If the submitted author ID doesn't exist, the insert breaches the foreign-key constraint. Since the referenced resource doesn't exist, the middleware again returns a **404** (e.g., "this author ID does not really exist").

### Advantages of global error handling (two, explicitly enumerated)
1. **"More robust and secure"** — because handling happens in one final gateway/middleware regardless of where the error originated, there is far less risk of forgetting to handle a particular condition. Counter-example: if a given repository method forgets to convert a unique-constraint violation into a meaningful message, and there's no global handler as a backstop, an unhandled DB error typically gets converted into a generic **HTTP 500 "internal server error"** — the user gets "something just went wrong, try again sometimes later" instead of the specific, actionable message ("the book already exists").
2. **"Reducing redundancy"** — without centralized handling, every repository method that could hit (in this example) three different kinds of database errors would need to duplicate the same conditional error-handling logic inline, which "significantly increases the redundancy of ... code and ... is also prone to more bugs."

![Architecture pipeline diagram](images/14_architecture_pipeline.jpg)
*[46:32] Pipeline diagram: "routing layer → Handler [taking name/desc payload] → Service → repository → DB query," with "book management" written above it and "500" marked as a possible outcome.*

![Global error handler middleware heading](images/15_global_error_handler_heading.jpg)
*[48:57] "Global error handler middleware" labeled on the board directly beneath the "repository → DB query" step of the pipeline.*

![Book-creation error codes](images/16_book_create_error_codes.jpg)
*[52:17] "① 400 -" and "② Database error (unique)" with "Code: 400, message: book already exists" and the route `/books/123` noted alongside.*

![GET /books/123 → 404 diagram](images/17_book_get_404_diagram.jpg)
*[55:25] `select * from books where id = (123)` → "'No rows'" → "② -404-", tracing the not-found path through the pipeline.*

![Global handler advantages](images/18_global_handler_advantages.jpg)
*[59:57] "1. More robust and secure" / "2. Reducing redundancy" — the two stated advantages of centralizing error handling.*

---

## 11. Security considerations in error handling [60:09 – 69:22]

Framed as "mostly related to the security aspect of error handling," with equal weight given to protecting the platform and protecting users — with an explicit statement that harming users is actually worse: "compromising the security of your users is worse than your platform because that harms your goodwill, your trust in the market."

### 1. Don't leak internal details in error messages
A default/global error handler that simply forwards whatever error bubbled up from a lower layer (e.g., a raw database error containing table names, index names, constraint names) directly to the user creates risk: "advanced users, ... malicious users[] can take details like your table names, your constraint names ... from your database internal details and ... try more advanced attacks, more advanced forms of SQL injection," making your platform an easier, more precisely-targetable attack surface.

**Rule of thumb:** understand what kind of error is being thrown and generate a message meant for the user — e.g., the default/fallback error handler should always return a generic message ("something went wrong," or the library's default "internal server error") rather than whatever internal detail bubbled up. Reaching the default 500 handler means every specific condition (validation, unique constraint, business error, etc.) has already been checked and ruled out — so by definition you don't know what the error is, and neither should the user.

### 2. Authentication endpoints and enumeration attacks
Authentication is "one of the most targeted modules" for attackers. The speaker recommends consulting the **OWASP cheat sheet** ("OAS cheat sheet") for detailed guidance on this and other workflows.

**Worked example — login endpoint (email + password):**
- Naive approach: check if a user exists for the given email; if not, return "a user with this email does not exist." If the user exists, check the password; if wrong, return "your password is incorrect."
- **Why this is dangerous:** it lets an attacker run a **two-stage enumeration attack**. Stage 1 — try many different email addresses with one password; every miss returns "user with this email does not exist," and a hit instead returns "your password is incorrect" — which reveals that a valid account exists for that email. Stage 2 — now that a valid email is confirmed, try many common passwords against just that account, with much better odds of success.
- **Fix:** return a single, generic response for both failure cases — **"invalid username or password" / "invalid email or password"** — so the two failure modes are indistinguishable to an attacker.

### 3. Logging discipline
General rule: never expose sensitive information — "user's email, users passwords, their API keys or their credit card numbers" — in logs, even logs you believe are confined to your own infrastructure. Reasoning: companies generating "hundreds of GBs of logs every day" typically route them through multiple third-party storage/analysis/observability services, and in major real-world data breaches it is precisely these leaked logs — when they weren't scrubbed of sensitive fields — that expose user data to "hundreds of malicious users."

Specific practice for authentication errors: never log the user's email; log the **user ID** instead, plus a **correlation ID**, which together give "enough context" for debugging without exposing identity/sensitive data.

![Security — final checklist](images/19_security_final_list.jpg)
*[68:57] Final board state for the security section: "Security" heading with "Something went wrong." (default error message), "Internal server error." (default 500 text), and "Logs" (logging discipline) listed underneath.*

---

## Key takeaways

- Errors are not exceptions to be designed away — they are a certainty in backend systems; the goal is a **fault-tolerant mindset**, not error elimination.
- The single most important strategy, repeated as the thesis of the video: **"the best error handling starts before error happens"** — proactive detection (health checks for the app, the database, external services, and core configuration) beats reactive firefighting.
- There are (at least) five named categories of backend error: **logic errors**, **database errors** (connection, constraint violation, query errors, deadlocks), **external service errors** (network, auth, rate limiting, outages), **input validation errors**, and **configuration errors** — each with different detectability and different handling strategies.
- Not all errors deserve the same response: **recoverable errors** (network blips, temporary resource exhaustion) suit retries/exponential backoff; **non-recoverable errors** suit containment and graceful degradation (fallbacks, cached data, disabling non-essential features).
- **Global error handling** (a single middleware that all errors bubble up to) is called "the final safety net" and gives two concrete advantages: more robust/secure handling (nothing falls through the cracks) and reduced code redundancy (no duplicated per-layer error logic).
- HTTP status-code mapping used consistently throughout: **400** = bad request / validation / user-caused constraint violations (e.g., duplicate unique key); **404** = requested or referenced resource does not exist (row-not-found, invalid foreign key reference); **429** = rate limited (retry with exponential backoff); **500** = unhandled/internal error, and it should always carry a generic message to the end user.
- Security cuts across all of this: never leak internal error/database details to users; never let auth error messages reveal whether an email exists (prevents enumeration attacks — return one generic "invalid username or password" message); never log sensitive data (email, password, API keys, credit card numbers) — log user ID + correlation ID instead.
- Data integrity is paramount: of everything in a system, only the data is truly irreplaceable, so backups, restore procedures, and transaction-log replay deserve top priority in recovery planning.
- This video is explicitly the mindset/theory installment in the series; deeper dives are promised for **configuration management** (next video) and **logging, monitoring, and observability** (the video after that).

---

*Method: transcript and storyboard sprite sheets fetched via yt-dlp (yt_fetch.py); the source video was downloaded locally (yt-dlp format 299, 1080p60) and 19 frames were extracted at native 1920×1080 with PyAV (frame_tools.py extract/scan), each hand-picked by scanning ±30–45s windows around candidate whiteboard states to capture the most complete, least-occluded version of each board page.*
