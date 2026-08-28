# 21.1. Backend Scaling and Performance Engineering: Part-1

**Video:** [21.1. Backend Scaling and Performance Engineering: Part-1](https://www.youtube.com/watch?v=z7kt_p44rjs)
**Channel:** Sriniously
**Duration:** 6451s (107:31 / ~108 minutes)
**Uploaded:** 2025-12-14
**Views (at capture time):** 24,313

**Context (from the video description):** "The Part-1 of a comprehensive guide to scaling and performance for backend engineers." Covers latency & percentiles (P50/P90/P99), throughput & utilization, finding & fixing bottlenecks, database performance (N+1, indexes, connection pooling), caching strategies & patterns, and vertical vs. horizontal scaling. Part of the "Backend from first principles" playlist (this is item 21/25). The description also links a Discord community and the channel's side project on tech history.

**Format note:** This talk is delivered entirely on a dark-background digital whiteboard (Excalidraw-style infinite canvas) with a small webcam picture-in-picture in the top-right corner. The presenter never occludes the board — the PiP sits in its own corner — so every capture below is a direct, unobstructed frame of the board at its fullest point before the canvas is cleared or panned to the next topic.

**IMPORTANT — this is Part 1 of 2.** The video (and its transcript) cuts off abruptly mid-sentence at 107:26, exactly at the end of the ~107:31 upload, in the middle of explaining distributed-systems trade-offs for horizontal scaling (load balancers, network partitions, failure detection). The continuation is covered in **Part 2**, a separate video with its own notes folder — treat the "Horizontal Scaling" section below as incomplete by design, not a capture error.

See `transcript.md` for the full auto-caption transcript (with an ASR-quirks legend) and the `images/` folder for all captured frames.

---

## Table of Contents

1. [Introduction](#1-introduction-000--150)
2. [What is Latency?](#2-what-is-latency-150--525)
3. [Why Averages Are Misleading](#3-why-averages-are-misleading-525--800)
4. [Percentiles: P50, P90, P99](#4-percentiles-p50-p90-p99-800--1450)
5. [Throughput Explained](#5-throughput-explained-1450--1755)
6. [Utilization & The Latency Curve](#6-utilization--the-latency-curve-1755--2855)
7. [Finding Bottlenecks: Measure, Don't Guess](#7-finding-bottlenecks-measure-dont-guess-2855--3640)
8. [Profiling & Distributed Tracing](#8-profiling--distributed-tracing-3640--4255)
9. [The N+1 Query Problem](#9-the-n1-query-problem-4255--5355)
10. [Database Indexes Deep Dive](#10-database-indexes-deep-dive-5355--6720)
11. [Connection Pooling (Internal vs External)](#11-connection-pooling-internal-vs-external-6720--7735)
12. [Caching Strategies & Invalidation](#12-caching-strategies--invalidation-7735--9100)
13. [Cache Hit Ratio](#13-cache-hit-ratio-9100--9340)
14. [Vertical Scaling (Scaling Up)](#14-vertical-scaling-scaling-up-9340--10000)
15. [Horizontal Scaling (Scaling Out)](#15-horizontal-scaling-scaling-out-10000--10731--cuts-off-continues-in-part-2)
16. [Key Takeaways](#key-takeaways)

---

## 1. Introduction [0:00 – 1:50]

"Scaling and performance" are two widely used buzzwords that are also, per the speaker, "equally important concepts when we are talking about systems, backends and infrastructure." The topic expands into many domains — scaling/performance means something different for browser/front-end systems than it does for infrastructure. This video scopes the discussion down specifically to backend engineering.

The plan: start from the most basic question — "what even we mean when we talk about performance" — and build up layer by layer to develop an intuition for how systems behave under load, where bottlenecks hide, and how to think clearly when a system is under load and "everything seems to be falling apart." The explicit goal is not to memorize a list of scaling techniques but to understand how to think about scaling and performance in a way that transfers "universally" to any system encountered in the future.

---

## 2. What is Latency? [1:50 – 5:25]

Framing question: "What do we actually mean when we say a system is fast?" Walkthrough of a modern web request:

1. A user is on a website/web app and clicks a button.
2. The browser (example given: Chrome) sends a request across the internet to the server.
3. The server receives the request, processes it, and "most likely interacts with our database" — to store or fetch information.
4. If needed, the server calls another API — example given: calling the API of an email service (transcribed as "recent," almost certainly **Resend**) to send an email to the user.
5. The server sends back a response — "typically it's a JSON response" — which travels back over the internet to the browser.
6. The browser parses the JSON / runs JavaScript processing and renders the UI — example given: "it renders a couple of cards."

![Intro sketch](images/01_intro_latency.jpg)
*[3:20] Whiteboard for this walkthrough: title "Scaling and performance," a stick-figure user clicking a button (orange arrow), a browser/server box (green), and a database cylinder icon — the request/response path used to introduce latency (the board was still being drawn through 3:20, a little past the 1:50 chapter mark).*

The total elapsed time from the user's click to the cards appearing on screen is **latency** — introduced as "one of the most fundamental concept when we are talking about performance." Latency is the actual phenomenon users are describing when they say an app is "slow" or "fast" — "it does not matter whether they know the word latency or not."

Key clarification: **latency is not a single number.** It's not as simple as saying "500 milliseconds" — latency varies request to request. Example: one request completes in 50ms, another in 200ms. Reasons given for the difference, since real-world traffic (unlike a whiteboard example) is not predictable:
- **Cache hit vs. miss**: the faster (50ms) request may have hit a CDN or an in-memory cache (transcribed as "radius," i.e. **Redis**) — data already sitting in fast persistent storage close to the user — versus the slower (200ms) request having to travel all the way to the server and do a database query.
- **Server load at arrival time**: the fast request may have hit an idle server, while the slow request arrived when the server was already concurrently processing around 50 other requests.

![Latency variance example](images/02_latency_variance.jpg)
*[6:47] "CDN → Redis → Cach" (board shorthand for "cache") with "50 ms / 200 ms" and "500 ms" annotated — illustrating why identical-looking requests can have very different latencies depending on cache hits and server load.*

---

## 3. Why Averages Are Misleading [5:25 – 8:00]

If you average the two example latencies (50ms and 200ms), you get ~125ms — but "does this particular number... say anything meaningful to you?" Averages are useful statistics for understanding systems in other contexts, but for performance specifically they "can be very misleading" and are, in the speaker's words, "pretty much useless... because the variations are very important."

Worked example: you measure 1,000 requests and get an average latency of 100ms. Hidden inside that average: 99% of requests completed in under 50ms, while the other 1% took around 5 seconds. That 1% "represent real users in your system that are having terrible user experience."

Scaled up: a backend serving 1,000,000 requests/day, where 10,000 of those requests (still 1%) had to wait 5 seconds — meaning those users saw a loading spinner for 5 full seconds. Taking the average of this traffic "will tell you that your system is performing very good... a few hundred milliseconds of latency," but "you will never understand the frustration" or "realize your system's limits" for that 1% experiencing alarming latency.

This is exactly why performance discussions use **percentiles** instead of averages.

---

## 4. Percentiles: P50, P90, P99 [8:00 – 14:50]

Framed as "lingo"/jargon you need before you can understand mechanics or follow different opinions in an ecosystem.

- **P50** (50th percentile): if P50 latency is 400ms, "50% of your users experience 400 milliseconds of latency."
- **P90**: if P90 is around 900ms, "10% of your users experience 900 milliseconds of latency."
- **P99**: if P99 is 2 seconds, "1% of your users experience the latency of 2 seconds" — equivalently, "99% of your users get a latency which is less than 2 seconds." The more intuitive framing: subtract the percentile from 100 to get the share of users affected (100 − 99 = 1% for P99; 100 − 90 = 10% for P90).

Drawn as a descending curve/graph: P99 (highest latency) → P90 → P50 (lowest), representing the tail of users experiencing progressively more latency.

Why backend engineers focus heavily on **P99 and P95** specifically — not merely "caring about unhappy users":
- The requests landing in the tail correspond to the system's **most complex business logic**, **most complex database queries**, and **most complex service-synchronization logic** — e.g., calling external services, sending emails, waiting on webhook calls.
- Users experiencing P99/P95 latency "mostly represent our most valuable customers" — e.g., a user making a payment or a purchase triggers more complex queries and business logic than a user "just browsing," so those tail-latency workflows disproportionately involve paying customers.

![Percentiles diagram](images/03_percentiles.jpg)
*[13:55] "P99," "P90," "P50" plotted as a descending curve, connected down to a circled note reading "Business / Database / entities / web..." — tying percentile tail-latency back to complex business/DB workflows.*

---

## 5. Throughput Explained [14:50 – 17:55]

**Throughput** is introduced as a companion metric to latency: latency tells you how long one individual request takes end-to-end; throughput tells you "how many requests our system can handle in a given time period" — typically measured in requests per second or requests per minute.

Why it matters: a system can show impressive latency at low load (e.g., ~150ms at 10 requests/second) but latency can jump dramatically as request volume increases (e.g., to 2 seconds at 1,000 requests/second). Understanding throughput together with latency answers practical, real-world questions — the examples given are framed around an e-commerce platform, a learning management system, or a platform selling courses:
- Can the system handle a **Black Friday** traffic spike (a single day where traffic surges to hundreds of thousands or millions of requests)?
- Can the system survive the load from an email campaign, or from being featured on a podcast or a popular website/blog?
- How many concurrent users, or requests/second, can be supported before more resources are needed?

Latency and throughput are connected, but not in an intuitively linear way: "as throughput increases... the amount of latency also starts increasing" — slowly at first, then "dramatically" after a point. This relationship is flagged as something the video returns to.

![Throughput diagram](images/04_throughput.jpg)
*[16:47] "150ms" and "10/sec" at top, then "1000/sec → 2sec." and "Black Friday?" below — sketching how latency jumps (150ms → 2 seconds) once request-per-second volume rises from 10/sec to 1000/sec, tying directly to the Black Friday traffic-spike example.*

---

## 6. Utilization & The Latency Curve [17:55 – 28:55]

### Ice cream shop analogy — utilization and perceived wait time

- **Sunday evening**, empty shop: you order, pay, and get your ice cream instantly. This is **low utilization with low latency** — low utilization because the worker isn't working hard (the shop is empty), low latency because the request is served instantly.
- **Tuesday lunchtime**, same shop, huge rush, you're standing in a long line. Even though the worker prepares each ice cream at the *exact same rate* as before (2 minutes each), your wait time is much longer — because you're waiting behind everyone else in line. "The workers work rate has not reduced at all," but "the perceived weight time the actual wait time has increased significantly" purely due to queueing.
- Mapped onto backend systems: at low utilization, the CPU grabs each request, processes it, and returns a response "almost immediately." As more requests arrive, each one waits for the request ahead of it, and requests "start forming a queue-like structure." **The higher the utilization, the longer the queue and the longer the wait time.**

![Utilization ice-cream-shop analogy](images/05_utilization_icecream.jpg)
*[19:45] Ice-cream-shop worker (pink) behind a counter labeled "with low latency," with a queue of stick figures (green, one highlighted blue as "you") forming in front — illustrating queueing under load even at a constant service rate.*

### Formal definition and the utilization/latency curve

**Utilization** = "the percentage of your systems capacity that is currently at use that is currently running actively" (i.e., the percentage of the system's capacity currently in use). At 0% utilization, the system is idle. At 100% utilization, the system "is maxed out... and it is at the brink of collapse."

The counterintuitive relationship: plotting latency (y-axis) against utilization (x-axis), intuition expects roughly linear growth as utilization rises. In reality, latency stays close to linear for a while but then, as utilization approaches 100%, "it does not stay linear anymore" — it "starts growing exponentially" instead. This exponential blow-up near saturation is called out as one of the most important and counterintuitive relationships in the whole talk.

![Utilization vs. latency curve](images/06_utilization_latency_curve.jpg)
*[23:01] Graph: x-axis labeled "utilizat" (utilization, cut off on the board) from 0% ("idle") to 100% ("maxed"), y-axis "latency" — curve rises gently at first then sweeps sharply upward near 100%, visualizing the linear-then-exponential relationship.*

### Highway analogy — capacity, congestion, and gridlock

- **50% capacity**: enough space for cars to overtake; traffic flows smoothly and travel times are predictable.
- **80% capacity**: more cars added; noticeable slowdowns because overtaking/lane-changing is no longer straightforward without compromising safety — drivers must "strategize" more.
- **90% capacity**: traffic becomes unpredictable — sometimes flows if cars are well-aligned, but impatient drivers cause jams; any single brake, lane-change, or merge triggers a "ripple effect" of honking traffic that can't move.
- **100% capacity**: cars occupy every spot; "no one can move... your whole pathway is blocked."

![Highway capacity/traffic diagram](images/07_highway_traffic.jpg)
*[25:15] Rows of car/box icons packed along a highway lane (green top/bottom rails), labeled "50%" — depicting the congestion levels described in the highway analogy as capacity rises toward 100%.*

### Headroom, buffer, and bursty traffic

The realization the analogy builds toward: **you cannot run systems at 100% utilization and expect them to perform well** — you need headroom/capacity in reserve to absorb traffic. In real production systems, "most systems run at 60 to 80% utilization," reserving the remaining ~20% as a buffer for traffic spikes.

Why the buffer matters even beyond average load: real traffic is not linear/metronomic — "traffic always comes in bursts." One minute can bring a flood of requests, the next minute zero, then a burst of a thousand more half an hour later. Even if *average* traffic sits well below capacity (e.g., 40–50%), bursts can spike the system instantly above 100% — and without a buffer, "your system will obviously crash."

![Buffer/headroom/bursts summary](images/08_buffer_headroom.jpg)
*[27:35] Final board state for this section: "60–80%," "buffer / headroom," "Bursts," and "20%" circled — the section's takeaway distilled into one diagram: run at 60–80% utilization, keep ~20% as headroom for bursty traffic.*

---

## 7. Finding Bottlenecks: Measure, Don't Guess [28:55 – 36:40]

When a system is "slow," it means something *specific* in it is causing the slowness — finding that specific cause is called **identifying the bottleneck**.

Common failure mode described: in practice, engineers often skip the step of actually finding the bottleneck and jump straight to "standard by the book" fixes learned from general advice: add caching, upgrade the database version (e.g., "we are running Postgres version 16, let's upgrade it to Postgres version 18"), or add more servers (horizontal scaling) if the server seems like it's the bottleneck. "Sometimes we do get lucky" and these generic fixes help — but "more often we spend days or weeks implementing solution to a problem that we do not actually have," while the real bottleneck stays untouched and the system remains slow.

### Worked example: the PATCH /products API

- An API — `PATCH /products/:id` — appears slow. First instinct: "the database is the problem" ("well the database is always the problem").
- Team adds Redis caching in front of the API. (The speaker interjects mid-explanation that caching an *update*/PATCH call "does not make any sense" — he reframes it as if this were a `GET` call fetching product details instead, to make the caching example coherent.)
- One week is spent implementing and deploying the caching layer to production. Result: **the API is still slow.**
- Second attempt: add granular timing/logging across the codebase — when the request arrives, when the DB query is called, when the cache is called, etc.
- Discovery: the database query only takes ~10ms, and the newly added Redis cache lookup takes ~5ms. But a **logging function** in the same service — writing to a remote logging service (example given: something "like elastic search") — was running **synchronously**, blocking the request for around **500 milliseconds** before the API resumed. (The speaker flags synchronous-vs-concurrent/parallel execution as a topic he's deliberately keeping high-level here, noting that "the next video of this playlist" — i.e., a different, later video in the "Backend from first principles" series, not necessarily Part 2 of this one — covers concurrency and parallelism "very extensively.")
- Conclusion: "the database was never a problem." The one-week caching effort missed the real bottleneck because the team "went by the books" instead of measuring — the actual culprit was the synchronous remote-logging call.

General lesson: many non-obvious components in an API's workflow can be the true source of latency, but engineers habitually blame the database, the indexing strategy, or the caching strategy — the "very obvious ones" — instead of measuring each component. Other example culprits given: a JSON or XML serialization step, or a fast codebase whose *response payload* is simply huge, making network transmission the actual latency source.

Core rule stated directly: **"without measuring you should never guess which component... is actually causing the latency... never guess, always measure."**

![Bottleneck example diagram](images/09_bottleneck_example.jpg)
*[32:35] `/products/:productId` `PATCH`/`GET` endpoint diagram with "Database ← Redis ← 1 query" — the caching-in-front-of-the-database setup from the worked example, before the synchronous-logging culprit was found.*

---

## 8. Profiling & Distributed Tracing [36:40 – 42:55]

**Profiling** is "the practice of measuring where your application... your system actually spends its time." Profilers attach to a running application and, during actual request processing, record a sample of request/response data — tracking which functions execute, when they start and end, and so on end-to-end.

Because a profiler's raw output is overwhelming (thousands of functions, each accounting for some fraction of total time), the **flame graph** tool makes it digestible: it shows the call stack over time, where functions taking more time appear wider, and functions called by other functions appear stacked on top. A visual glance at a flame graph lets you guess where the application is spending its time without reading raw numbers.

The first time you look at real profiler output, "you'll be surprised because the bottleneck in most real world applications... is never where you expect." Examples given: you expect the CPU-bound business logic to dominate, but the actual time sink is JSON serialization; or you expect database queries to dominate, but the actual culprit is an external API call made inside a loop.

Important limitation: profilers are, in the speaker's experience, **"not very good at IO bound task"** (IO-bound tasks, plural, in the speaker's terms) — database queries, file handling, serialization, or external API calls (anything waiting on input/output). Profilers are better suited to **CPU-bound** tasks, where the application is actively using CPU cycles for computation. But "most of the time our backend applications... performance problems are IO bound" — unless the workload involves image processing or machine-learning-style computation, "mostly in a typical SaaS application it's always the IO bound task that cause performance related problems," and CPU profilers aren't good at catching or measuring those.

That gap is filled by **distributed tracing**, described as falling under the category of **observability**. Tracing follows a single request as it flows through the system, recording timestamps for when it entered each component, when a database query started, when a particular function started/finished executing, when an external API call began, etc. Example given: after setting up distributed tracing, you might discover that a request to `products/:productId` (id = 5) spent only **2 milliseconds** in the actual business/API logic but around **800 milliseconds** at the database query level — immediately telling you where to focus optimization effort.

![Profiling / flame graph diagram](images/10_profiling_flamegraph.jpg)
*[39:19] "flame graph" labeled above a box-shaped call-stack sketch with "DB" and "JSON" annotated — illustrating how a flame graph visualizes time spent across functions/components, here hinting at DB vs. JSON-serialization time.*

---

## 9. The N+1 Query Problem [42:55 – 53:55]

Databases are typically the first (and often correct) suspect for backend performance problems, because they do the hard work: durable on-disk storage, consistency guarantees under concurrent reads/writes, locking, and executing complex queries across millions or billions of rows — "we cannot really blame databases directly for all our performance problems," but some issues are common, "low-hanging" patterns.

### The problem, introduced via a front-end example

A React blog app needs to show a homepage list of ~20 blog posts, each with its author's name — but the author's name isn't included in the list API response. Naive fix: make one API call to fetch the list, then loop over each of the 20 posts making a *separate* API call to fetch that post's author — 20 additional calls, for **21 total API calls** to render one page.

This access pattern is called **N+1 query**: one query fetches N items, then N more queries each fetch one piece of detail about those items. Scaling this up: 20 items → 21 calls; 100 items → 101 calls; 1,000 items → 1,001 calls — the number of network calls grows **linearly** with the number of items shown, which "any engineer can feel... is something wrong here": "we should not be making thousand requests for showing thousand items."

Even setting aside that obvious problem, each database query carries real overhead: network transmission between the application server and the database server, a TCP connection setup (unless connection pooling is used — covered later), and, once the query reaches the database, query parsing, execution planning, actual execution, and returning results. Even if a single query takes only 5ms, 1,000 queries add up to 5,000ms (5 seconds) of loading — "not a very good user experience at least by the standards of 2025."

### The fix: bulk fetching

Instead of one call per item, collect all needed IDs (e.g., all author IDs) into a single array/list and fetch them all in one request — one query to fetch all posts, and one more query to fetch all their authors: **two queries total**, regardless of whether you're showing 20, 100, or 1,000 items.

### Where N+1 actually happens: the server/database boundary

Reframing from the server's perspective: the server doesn't store data itself — it fetches everything from the database. So "the N+1 query problem is actually at our server level, not at our front end level"; the front-end example was just used for intuition, but the real, traditional N+1 problem happens between the server and the database, when the server *is itself* the "front end" for the database.

Classic anti-pattern code shape (paraphrased from the transcript): fetch a list of posts via something like `db.select posts where user_id = ...`, then loop over the resulting array running `select author from users where user_id = author_id` once per post.

### The fix at the ORM level

Modern ORMs provide primitives specifically to avoid this: Django offers `select_related` (for foreign-key relationships) and `prefetch_related` (for many-to-many relationships); Ruby on Rails offers `includes`; TypeScript-style ORMs offer `left join`/`select` constructs. Regardless of which ORM (Prisma, Drizzle, and others are named), "all of these... have primitives to bulk fetch or to fetch data using joins." For raw SQL, the equivalent fix is simply using joins (left join, inner join, etc.).

Why N+1 is especially easy to fall into with ORMs specifically: ORMs let you write data-access code using ordinary language constructs (arrays, for-loops) — e.g. `posts = await db.select.posts(where ...)` followed by `for post in posts: await fetch author information`. Because "it looks like normal code" / "your typescript code," engineers don't naturally think about how the ORM translates these statements into raw SQL behind the scenes. This is why modern ORMs offer an option to print the actual SQL they generate, so developers can verify during development whether the query pattern being executed is the one they intend.

Guidance: "always try to use joins and your ORM's bulk fetch constructs to avoid the N plus problem" — i.e., the N+1 problem.

![N+1 query problem diagram](images/11_n1_query_problem.jpg)
*[44:14] "N+1 query problem" heading over a "blog" grid sketch (posts/items as small boxes) — setting up the blog-list-with-authors scenario used to introduce N+1.*

![N+1 bulk-fetch fix](images/12_n1_bulk_fetch.jpg)
*[48:20] "Bulk," "fetch_authors," `authorId = [1,2,3,4,5]`, circled "1 query — Posts / 1 query — Authors" — the bulk-fetch fix: collect all needed IDs and resolve them in a single query instead of one query per item.*

![N+1 ORM join/includes fix](images/13_n1_orm_join.jpg)
*[52:25] "includes / join" circled above an "ORM" cloud, with `posts = await db.select.posts(where...)` and a `for post...` loop below it — illustrating the ORM-level fix (`select_related`/`prefetch_related`/`includes`/joins) versus the naive looped-query pattern.*

---

## 10. Database Indexes Deep Dive [53:55 – 67:20]

"The most common source of database performance problems involves indexes — or, to be more specific, the lack of indexes, the absence of indexes."

### The library analogy

Imagine a library with around a million books spread across many shelves, sections, rooms, and floors, with **no catalog** — no way to know which books live where. If a reader asks for all books by a specific author (example: "John Green"), the librarian's only option is to walk the entire library, examine every single book, and collect matches — taking "probably... 3 days." Worse, if the same or another user makes the same request again later, the process repeats from scratch (books get reshelved randomly after use).

This activity — the librarian having to "walk through the entire library examining every single book" — is exactly what a database calls a **sequential scan**, also called a **full table scan**: going through every row of a table to check whether it matches, collecting matches, and returning results. In real databases this doesn't take three days — "somewhere between 1,000 milliseconds or 2 seconds if it is a very large table" — but by modern performance standards, "this is still slow."

The fix, in the library analogy: maintain a **catalog** organized alphabetically by author name, storing the exact shelf/section location of every book by that author — enabling direct retrieval, taking around **2 to 3 minutes** "depending on how big your library is," instead of a full walk-through.

### Mapping to database indexes

This catalog corresponds to a database **index** — "typically a data structure and usually it is a B tree index" (other types exist, e.g. hash indexes, but B-tree is the running example). A B-tree index "maintains a sorted copy... of all the values of a column" — e.g., indexing a `posts` table on `author_id` keeps a sorted list (1, 2, 3, 4, ...) with pointers to matching rows, so a search for "all the books of author three" uses the pointer relationship to jump straight to the matching rows instead of scanning every row.

Concrete performance numbers given: for a table of a million rows, a sequential scan takes around **4 seconds**; with an index in place, the same lookup takes roughly **40ms to under 100ms** — "a huge performance improvement."

![Index intro — library/O(1) sketch](images/14_index_intro.jpg)
*[54:19] "Indexes = O(1)" circled above a shelf/library sketch (rows of books/shelves) — the library-catalog analogy mapped onto the concept of an index giving near-constant-time lookups.*

![Sequential scan vs. B-tree index diagram](images/15_seqscan_vs_btree.jpg)
*[58:20] "Sequential scan / full table scan = O(n)" vs. "index = B-tree," with "sorted copy" and a "T" (table) plus cylinder/disk icons — contrasting full-table-scan cost against the sorted, pointer-based B-tree index structure.*

### The cost of indexes

Indexes are **not free** — two costs are called out:
1. **Storage space**: the sorted list of values plus pointers to rows has to be stored somewhere, and grows as the underlying table grows.
2. **Write-path cost (the "more problematic" one)**: every index on a table must be updated on every `INSERT`, `UPDATE`, or `DELETE` against that table, to stay in sync so `SELECT` queries return correct results. Index every column "for every column of your table" and every write operation now has to update every one of those index structures — causing "huge latency numbers" and significantly slowing all write operations.

![Index write-cost diagram](images/16_index_write_cost.jpg)
*[62:20] "insert/update/delete O(...)" annotated over a "book id / authorId" sketch with boxes and a line — depicting the write-side cost: every index must be kept in sync on every insert/update/delete.*

### Practical indexing guidance

- At migration/table-design time, index columns you already know will be queried often — e.g., a foreign key like `author_id`, since "searching all the books of an author" is an obvious, common access pattern. (Note: the primary key/ID column is already indexed by default — "at least that is the case for Postgres" — so it doesn't need to be manually indexed.)
- For non-obvious columns, **wait and monitor** rather than guessing: use logs/traces to find which endpoints are hit most frequently, then use distributed tracing to identify which specific database query has high latency due to a missing index (example given: an `ISBN number` column) — only then add the index. "You should be very cautious and not be very generous when you are defining different indexes on your table."

### Composite and covering indexes

- **Composite index**: an index spanning multiple columns, e.g. `(user_id, created_at)`. This optimizes a query filtering on both columns better than two separate single-column indexes would. **Order matters**: a composite index on `(user_id, created_at)` also helps a query that filters *only* on `user_id` (the leading column), but does **not** help a query that filters only on `created_at`.
- **Covering index**: example given — a `departments` table with around 100 columns, but the application only ever needs the `name` and `id` columns. A covering index on `name` lets the database serve matching queries entirely from the index, without going back to the underlying table row to fetch data. You can cover more columns, but a larger covering index costs more storage — "you have to carefully analyze if this is worth it or not."

![Composite / covering index diagram](images/17_composite_covering_index.jpg)
*[64:48] "Composite | Covering" heading over a scribbled index sketch, with "(userId, createdAt)" and "department" annotated — the composite-index (multi-column, order-sensitive) and covering-index (serve-from-index-only) concepts.*

### Finding what to index: EXPLAIN ANALYZE

The practical answer to "how do you actually know which field to index?" is `EXPLAIN ANALYZE` (available in many databases — transcribed at one point as "excellent analyze"). Prefixing a query with `EXPLAIN ANALYZE` shows exactly how the database executed it: which table it started from, what it joined with, which index (if any) it used, and the full query execution plan. Look for sequential/full-table scans on large tables as index candidates; after adding an index, re-run `EXPLAIN ANALYZE` — it should now report an **index scan** instead of a sequential/full-table scan, and the query "should naturally feel much faster."

Combined method for the whole section: use **distributed tracing** to find the exact slow database query, then use **EXPLAIN ANALYZE** to find the exact column(s) that need indexing.

![Explain analyze diagram](images/18_explain_analyze.jpg)
*[67:20] "How? Analyze / Explain" doodle over overlapping oval shapes with a "Seq" label (short for "sequential") — sketching the EXPLAIN ANALYZE workflow for discovering whether a query is doing a sequential scan.*

---

## 11. Connection Pooling (Internal vs External) [67:20 – 77:35]

Realization framed as something that only becomes visible at scale: database connections "are not as cheap as you thought" — locally they're so cheap you never think about them, but "when you start scaling... they can get very expensive."

### What actually happens on connect

Establishing a database connection involves: a **TCP connection** (a three-way handshake — SYN/ACK-style, described as going "into the network engineering domain"), any necessary **authentication**, negotiating **encryption** (public/private key infrastructure), setting up **session state** for data access, and the database **allocating memory** (some megabytes) for that connection.

### Two problems this creates at scale

1. **Repeated setup cost**: if the backend opens a brand-new connection for every single database operation and closes it immediately after, "you'll keep paying" the connection-setup cost — in latency — on every single HTTP request/query.
2. **Connection limits**: databases cap the number of concurrent connections — a typical Postgres instance might allow somewhere around 400–600 connections depending on configured memory/CPU. A traffic spike or a big sale day can let the backend exhaust that limit while concurrently serving hundreds, thousands, or tens of thousands of requests per second/minute — crashing the database.

### The fix: connection pooling

Instead of opening a new connection per query, the server talks to a **pool** (a middleman) that maintains a set of already-open, idle connections. The server borrows a connection from the pool, uses it for the query, and returns it — the pool keeps it open (for a configurable duration) so the *next* query can reuse it instead of paying setup cost again.

![Connection setup cost diagram](images/19_connection_setup_cost.jpg)
*[70:02] Server icon with "authentication / negotiation / session" plus a memory icon annotated "X memory MB" — enumerating everything that happens (handshake, auth, encryption negotiation, session state, memory allocation) each time a new DB connection is opened.*

### Internal vs. external pooling

- **Internal pooling**: most modern database drivers provide pooling at the application level — the driver itself maintains the pool. It's called "internal" because it's specific to a single server instance. **Problem at scale**: with horizontal scaling, *each* server instance maintains its own internal pool. Worked example: traffic spikes and Kubernetes autoscaling adds two more server instances (three total); each maintains an internal pool of ~150 connections, for a theoretical maximum of ~450 connections across all three — but the database can only handle ~300. When combined traffic pushes the instances toward ~400 connections, the database crashes because the *aggregate* pool limit was exceeded without any single instance realizing it.
- **External pooling**: a single, shared external pooler that *all* server instances talk to. For Postgres, the named example is **PG Bouncer** — "a very lightweight connection pooler for Postgres," open source. Re-running the same scenario: Kubernetes still adds two more instances, but now a single external PG Bouncer pooler maintains one shared pool (e.g., 250–300 connections) that every instance accesses over the network, and PG Bouncer alone talks to the database — so the database's real connection limit is never blown through unexpectedly by an uncoordinated traffic spike.

Guidance: in production, prefer an external pooler like PG Bouncer over internal pooling — "especially if we are aware of our... traffic spike patterns."

![Connection pool concept diagram](images/20_connection_pool.jpg)
*[72:38] "Pool" blob with a "2" and connection arrows plus a bracketed "Connection" label — the general pooling concept: the server borrows/returns connections from a shared pool instead of opening a fresh one each time.*

![External pooler (PG Bouncer) diagram](images/21_external_pooler_pgbouncer.jpg)
*[76:27] Three server boxes feeding into a shared pool labeled "250 or 300," connected on to a database cylinder — the external-pooler (PG Bouncer) architecture: one shared pool serving multiple horizontally-scaled server instances.*

**Section recap** (stated explicitly in the talk): the database-performance topics covered so far are (1) the N+1 query problem, (2) indexing strategy, and (3) the overhead of connection creation/destruction and the importance of pooling.

---

## 12. Caching Strategies & Invalidation [77:35 – 91:00]

Even after query optimization, correct indexing, and connection pooling, the database can still be the bottleneck — the next lever is **caching**.

The core idea: "store the results of any expensive operation" (e.g., a complex database query) in a cache such as Redis. The next request checks the cache first as a "detour"; on a hit, it returns the cached response directly instead of taking the expensive path — e.g. going from ~500–800ms down to ~50ms. "With just one move we were able to reduce the perceived latency from 800 milliseconds to 50 milliseconds."

### Cache invalidation

Quoted (as a well-known line, not the speaker's own): **"There are only two difficult problems in programming... one is naming things... and the second one is cache invalidation."** Not an exaggeration, per the speaker, because invalidation touches so many layers at once — servers, CDNs, client browsers, reverse proxies, and more — and because once the underlying data changes, stale cached data can no longer be served; it must be kept in sync somehow.

Two primary techniques:
1. **Time-based expiration**: decide upfront how long an entry stays valid (e.g., 5 or 10 minutes); after that, the cache expires and the next request consults the original source. Problem: choosing the *optimal* expiration time depends on access patterns and request frequency, which differ per endpoint/service.
2. **Event-based invalidation**: whenever the underlying data changes (example: a user updates their profile), the same code path that performs the update also explicitly deletes/invalidates the corresponding cache entry, so the next `GET` finds no entry and re-fetches fresh data from the database. Downside: developers must remember to invalidate the cache at *every* place the data can be updated — miss even one, and users risk seeing stale data.

![Cache invalidation diagram](images/22_cache_invalidation.jpg)
*[82:19] "1) Time based" and "2) Event based" listed under a cache-invalidation sketch — the two primary invalidation techniques described in the talk.*

### Where the cache lives: local vs. distributed

- **Local caching**: an in-process data structure (e.g., a dictionary/map) held in a single server's own memory. Problem: with, say, 10 server instances, each holds its own separate local cache — leading to **cache inconsistency** across instances.
- **Distributed caching**: an external caching service — **Redis**, **Memcached**, or the newer **Valkey** are named. All server instances talk to the same caching server, eliminating that inconsistency. Trade-off: fetching a value now requires a network round trip. In-memory local caching is "almost instant" (~2–3ms depending on payload size and serialization), whereas even an *internal* network round trip costs "at least" ~50ms.
- **Tiered caching**: many systems use a small local cache for the "hottest" data (the most in-demand data, per whatever recency/frequency algorithm is in use) backed by an upstream distributed cache like Redis. A request checks the local cache first, then the distributed/global cache; depending on the caching algorithm, a value pulled from the global cache may then be written into the local cache if it's judged "hot" enough.

![Local vs. distributed cache diagram](images/23_local_vs_distributed_cache.jpg)
*[86:05] "Redis / Memcached / Valkey" listed with "2–3" and "50 ms" annotated (milliseconds) — comparing local in-memory cache latency (~2–3ms) against the network round-trip cost (~50ms) of a distributed cache.*

### Caching patterns

Three main patterns:

1. **Cache-aside** (a.k.a. **lazy loading**) — described as the most commonly used and most intuitive pattern, "even if we don't know that this is the name of that pattern." Flow: a request (example: `/users/2`) checks the cache first; on a hit, return immediately; on a miss, query the database, save the result into the cache, then return the response. On an update, the application code explicitly deletes/invalidates the corresponding cache entry so the next `GET` is forced to refresh from the database.
2. **Write-through** — instead of invalidating the cache on update, this pattern updates **both** the cache and the database at the same time on every write. Advantage: "there is never a cache miss" for that data. Disadvantage: the write operation takes a few milliseconds longer, since it must write to both the database and the cache before returning success.
3. **Write-behind** — on an update, only the cache is updated first (fast) and success is returned immediately; the database write happens **asynchronously** afterward. This avoids the added latency of writing to both layers synchronously. Disadvantage: if the asynchronous database write later fails, the cache and database end up in an **inconsistent state**.

![Cache-aside pattern diagram](images/24_cache_aside_pattern.jpg)
*[88:50] Database cylinder feeding into a "Cache" box with `/users/2`-style request arrows looping through it — the cache-aside (lazy-loading) flow: check cache, on miss query the DB and populate the cache, return the response.*

![Write-through / write-behind diagram](images/25_write_through_behind.jpg)
*[90:42] "Write-thru" (green) and "Write-behind" (orange) labeled over connected loop sketches — contrasting the write-through pattern (write DB + cache synchronously) against write-behind (write cache first, DB asynchronously).*

---

## 13. Cache Hit Ratio [91:00 – 93:40]

**Cache hit rate/ratio**: the percentage of requests successfully served from the cache versus the percentage that fall through to the original source (the database). Example: a 90% cache hit rate means 90% of requests are served from the cache and only 10% reach the database — "90% is a very good cache rate" (i.e. cache hit rate). By contrast, a hit rate as low as 20% signals a real problem in the caching algorithm or pattern that needs to be found and fixed.

Three factors called out as affecting cache hit ratio:
1. **TTL** (time-to-live / automatic expiry): a larger TTL keeps more items cached longer, raising the odds of a future hit — but risks staleness. Example given: a 7-day TTL "completely defeats the purpose of setting a TTL in the first place," forcing you to "actively fight the problem of staleness."
2. **Cache size**: a larger cache (more memory) can hold more data and therefore absorb more hits — "pretty obvious."
3. **Data access patterns**: understanding which endpoints are frequently accessed, and when, i.e. understanding user behavior, is necessary for a caching strategy to actually work. Without that understanding, hit ratio "is not going to work" and you won't see a good hit ratio (e.g., 70–80%).

![Cache hit ratio factors diagram](images/26_cache_hit_ratio.jpg)
*[92:47] "20%," "TTL," and "Cache Size" listed as factors, with request-flow arrows above — the three levers (TTL, cache size, access patterns) that determine cache hit ratio.*

---

## 14. Vertical Scaling (Scaling Up) [93:40 – 100:00]

The underlying question motivating both scaling strategies: as traffic and user base grow, the resources on existing servers become insufficient — "how do you actually get" more capacity? Two fundamental approaches exist: **vertical scaling** and **horizontal scaling**.

**Vertical scaling** ("scaling up") means replacing an existing server with a bigger, more powerful one. Concrete upgrade paths given:
1. **CPU** — add more cores (2, 4, 8, etc.).
2. **Memory/RAM** — e.g., 2GB → 4GB → 8GB → 16GB → 28/32GB.
3. **Storage** — e.g., 30GB → 300GB → 1TB, plus upgrading to SSDs/NVMe SSDs for faster access.
4. **Network card** — modern cards offering 10 Gbps and similar, for handling more internet traffic.

### Advantages

Vertical scaling's core appeal is **simplicity and intuitiveness**: "your architecture... does not change at all" — no need to think about statelessness or other distributed-systems code-level concerns; "just go ahead and upgrade your machine." Capacity effectively scales by simple multiplication: a server with twice the CPUs "can handle roughly twice as many requests," and a server with twice the RAM "can cache in local twice as much data." Economically, a server with twice the power "typically costs less than two servers of half of its size," and you also avoid the operational overhead of managing multiple machines — security, backups, maintenance, load balancers, and distributed state.

![Vertical scaling upgrades diagram](images/27_vertical_scaling_upgrades.jpg)
*[97:09] Numbered list (handwriting partly illegible): "1) CPU" with a "2yr"-like annotation, "2) Mem — 2, 4-8-16" with "2x," "3) Storage = Big" with "2x" and "SSD," "4) Network" with "1Tb," plus an "x2" note at top-left — the vertical-scaling upgrade paths (CPU, memory, storage, network) and their roughly 2x capacity-per-upgrade framing.*

### Disadvantages — the hard limits

- **Hard ceiling**: no matter how much money is spent, there is always a hardware ceiling on how powerful a single machine can be. Even the largest cloud-provider instances (GCP, DigitalOcean, etc. are named generically) top out at some maximum (example: "32 cores") — beyond that, there is no further vertical scaling available.
- **Single point of failure**: one very powerful server (example: 32 cores, 96GB RAM) is still one server. If it crashes — for any of the many reasons servers crash, e.g. a dependency issue — the *entire* application/platform becomes unavailable for that whole window (example given: 2 hours of downtime). This risk can be mitigated with standby servers or automatic failover, but the fundamental single-point-of-failure risk remains.
- **No geographic distribution**: even a very powerful single server sits in one physical location. Example: the server is in the USA while 40% of the user base is in India — that 40% experiences increased latency compared to the other 60%, and there is nothing a single vertical server can do to reduce that gap.

![Vertical scaling limits diagram](images/28_vertical_scaling_limits.jpg)
*[100:00] "2) Single point of failure" labeled over a server-box sketch with "2hr" and "Slow" noted — illustrating the downtime-window risk of relying on one (however powerful) server.*

---

## 15. Horizontal Scaling (Scaling Out) [100:00 – 107:31 — cuts off, continues in Part 2]

Horizontal scaling takes the opposite approach: instead of replacing a server with a more powerful one, add **more instances** of a similarly-sized server working together — "instead of one powerful machine serving all your user base, you have multiple medium-sized medium powerful machine serving your whole user base" (i.e., many medium-powered machines instead of one powerful one).

### Advantages (explicitly flagged as "theoretical" — a point the speaker says he'll revisit)

1. **Linear capacity scaling**: if one server can handle 1,000 requests/second, five servers can (in theory) handle 5,000 requests/second.
2. **No hard limit**: for a big campaign or traffic surge, "just keep adding" more instances — "you never ever hit a hard limit," since there is no cap on how many servers can work together.
3. **Redundancy**: if one server instance fails, it "has no effect on your user traffic" — traffic is redistributed among the remaining instances.
4. **Geographic distribution**: instances can be placed in different geographic locations, with a **load balancer** (flagged as the next topic) routing each request to the user's nearest server to minimize latency.

![Horizontal scaling redundancy diagram](images/29_horizontal_scaling_redundancy.jpg)
*[103:04] Row of server-instance boxes labeled "1000s, 500/x" with "Redundancy" written below — depicting multiple horizontally-scaled instances collectively absorbing load and providing failure redundancy.*

### Disadvantages — the complexity vertical scaling avoids

"Of course, there cannot be only pros" — horizontal scaling's downside is the complexity that vertical scaling completely sidesteps. Questions raised (posed rhetorically, as problems the industry has answers for but that all involve trade-offs):
1. **Load balancing**: the moment you add a second server instance, you need a **load balancer** to distribute requests — a brand-new component/complexity in the infrastructure stack — and you must also choose a load-balancing *algorithm*.
2. **Keeping servers in sync**: e.g., if a user updates their name on server one, how does server two learn about that update?
3. **Network partition handling**: what happens if the network connecting the server instances fails — how do the servers keep communicating, and what happens if they then make redundant or conflicting decisions as a result?
4. **Failure detection and re-routing**: with, say, three server instances, how do you detect that one has died, decide when to stop routing traffic to it, and decide when to resume routing to it once it comes back online?

Closing framing for this (unfinished) section: all of these questions have known answers, but the answers are complex and involve trade-offs, because this is now **distributed computing** — and "distributed systems... do not really get rid of problems for us. they just transform one set of problem to a completely different set of problem" by making a certain amount of trade-off. Sometimes the new set of problems is more favorable than the original; sometimes the original problems were more solvable than the new ones — and picking which set of problems (and which set of questions) you'd rather deal with is itself the design decision.

**The transcript and video end here mid-sentence** (107:26, against a 107:31 total runtime), right after raising the network-partition/failure-detection questions above — this cut-off is exactly where **Part 2** of the series picks up (covered in a separate video and its own notes folder).

![Horizontal scaling complexity diagram](images/30_horizontal_scaling_complexity.jpg)
*[107:30] "Sync?" and "Serv 1 / Serv 2 / UserA" (Server 1 / Server 2 / User A) scrawled over a dense tangle of connected server/network icons — the messy web of synchronization, load-balancing, and network-failure questions horizontal scaling introduces; the last board state before the video cuts off.*

---

## Key Takeaways

- **Latency is not one number.** It varies request to request due to cache hits/misses, server load at arrival time, and more — never summarize it with a single figure.
- **Averages hide the users who matter most.** A great-looking average can hide a painful tail (1% of users waiting 5 seconds on a million-request/day system). Use **percentiles** (P50/P90/P99) instead, and pay particular attention to **P99/P95**, since tail latency usually corresponds to your most complex logic and your most valuable (paying) users.
- **Throughput and latency are linked non-linearly.** Latency creeps up slowly as throughput rises, then blows up dramatically past a threshold — understanding both together is what lets you answer whether the system can survive a Black Friday traffic spike or a sudden surge from a podcast/blog feature.
- **Utilization vs. latency is exponential, not linear**, near saturation (the ice-cream-shop/highway analogies). Real systems should run at roughly 60–80% utilization, keeping ~20% headroom, because real traffic arrives in unpredictable **bursts**, not a steady metronome.
- **Never guess a bottleneck — measure it.** The PATCH `/products` example shows a week wasted adding caching to the wrong layer because nobody measured first; the real culprit was a synchronous logging call. Add granular timing, then trust the numbers over intuition ("the database is always the problem" is often wrong).
- **Profilers and distributed tracing solve different problems.** Profilers (and flame graphs) are strong for CPU-bound work but weak for IO-bound work (DB calls, file I/O, external APIs, serialization) — which is most of what backend systems actually spend time on. Distributed tracing fills that gap by timing a request as it crosses component boundaries.
- **N+1 queries turn showing N items into N+1 network round trips.** Fix by bulk-fetching IDs into a single query (or using ORM primitives like Django's `select_related`/`prefetch_related`, Rails' `includes`, or SQL joins) instead of looping per item — always check the SQL your ORM actually generates.
- **Indexes trade write cost for read speed.** A B-tree index turns an O(n) sequential/full-table scan into a near-instant lookup, but every insert/update/delete must now update every index on that table — so index deliberately (known access patterns up front, everything else driven by tracing + `EXPLAIN ANALYZE`), not exhaustively. Composite indexes are order-sensitive; covering indexes can serve a query entirely from the index at the cost of a bigger index.
- **Database connections are expensive at scale.** TCP handshake + auth + encryption negotiation + session setup + memory allocation happens on every new connection — pool connections instead of opening/closing per query. Prefer an **external** pooler (e.g., PG Bouncer) over per-instance internal pooling once you're horizontally scaled, since internal pools can collectively exceed the database's real connection limit without any single instance knowing it.
- **Caching buys speed at the cost of a hard invalidation problem.** Time-based (TTL) invalidation is simple but risks staleness or requires tuning; event-based invalidation is precise but requires discipline (every write path must remember to invalidate). Local caches are fastest but inconsistent across instances; distributed caches (Redis/Memcached/Valkey) are consistent but pay a network round trip — hence tiered caching. Know the three access patterns: cache-aside (lazy, most common), write-through (never a miss, slower writes), write-behind (fast writes, risk of inconsistency on DB-write failure).
- **Cache hit ratio is driven by TTL, cache size, and how well you understand your users' access patterns** — a low hit ratio (e.g., 20%) means the caching strategy itself needs fixing, not just more caching.
- **Vertical scaling is simple but hits a hard ceiling.** No code/architecture changes, cheaper per unit of power, but bounded by the biggest machine a cloud provider sells, creates a single point of failure, and can't help with geographic latency.
- **Horizontal scaling trades a hard ceiling for distributed-systems complexity.** Theoretically linear capacity, redundancy, and geographic distribution — but introduces load balancing, cross-server sync, network-partition handling, and failure detection/recovery, none of which vertical scaling requires. This is exactly where Part 1 cuts off — **continued in Part 2.**

---

*Method footer: notes assembled from YouTube auto-captions + chapter markers (yt-dlp), cross-checked against storyboard sprite sheets (ink-mass/board-page segmentation) to locate each whiteboard "page," then captured at native 1920×1080 by downloading the source stream (format 299, 1080p60) and extracting exact frames locally with PyAV — no browser session or compositing needed, since the presenter's webcam PiP never occludes the board.*
