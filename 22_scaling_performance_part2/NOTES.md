# 21.2. Backend Scaling and Performance Engineering: Part-2

**Video:** [21.2. Backend Scaling and Performance Engineering: Part-2](https://www.youtube.com/watch?v=sOhAopEwjH4)
**Channel:** Sriniously
**Duration:** 8290s (138:10 / ~138 minutes)
**Uploaded:** 2025-12-28
**Views (at capture time):** 18,047

**Context (from the video description):** "The Part-2 of a comprehensive guide to scaling and performance for backend engineers." Covers statelessness & horizontal scaling, load balancers & algorithms, database scaling (read replicas, sharding), CDNs & edge computing, asynchronous processing, microservices vs. monolith, and serverless computing. Links a "Serverless deepdive" playlist and a Discord community. Part of the "Backend from first principles" playlist (this is item 22/25).

**IMPORTANT — this is Part 2 of 2.** The video opens by picking up exactly where Part 1 left off — mid-discussion of horizontal scaling — after a scheduling note from the speaker: "I divided this video into two parts because of some frame corruption issue in my recording software. Dividing videos into part one, part two is not my intention, but I had to do it for this one." See the sibling folder `21_scaling_performance_part1/` for Part 1's notes (latency/throughput fundamentals, database performance, caching, vertical vs. horizontal scaling — cutting off mid-sentence on load-balancer/network-partition questions, which this video resolves).

**Format note:** Delivered entirely on a dark-background digital whiteboard (Excalidraw) with a small webcam picture-in-picture in the top-right corner that never occludes the board — every image below is a direct, unobstructed capture of the board at (or just before) its fullest point.

See `transcript.md` for the full auto-caption transcript (with an ASR-quirks legend) and the `images/` folder for all 35 captured frames.

---

## Table of Contents

1. [Statelessness: The Key to Horizontal Scaling](#1-statelessness-the-key-to-horizontal-scaling-000--911)
2. [Load Balancers & Algorithms](#2-load-balancers--algorithms-911--2747)
3. [Database Scaling: Read Replicas & Sharding](#3-database-scaling-read-replicas--sharding-2747--5122)
4. [Content Delivery Networks (CDNs)](#4-content-delivery-networks-cdns-5122--6503)
5. [Edge Computing](#5-edge-computing-6503--7325)
6. [Asynchronous Processing & Background Jobs](#6-asynchronous-processing--background-jobs-7325--9043)
7. [Microservices vs. Monolith](#7-microservices-vs-monolith-9043--10409)
8. [Serverless Computing](#8-serverless-computing-10409--13047)
9. [Key Takeaways & Mental Models](#9-key-takeaways--mental-models-13047--13810)

---

## 1. Statelessness: The Key to Horizontal Scaling [0:00 – 9:11]

The video opens with a recap pointer, then names the core idea directly: "a very important property when we are talking about horizontal scaling is statelessness. The key enabler or the key property that makes horizontal scaling possible is this property which is statelessness." (A minute later the speaker restates the same idea using the word "called": "the only reason horizontal scaling is possible because of this property which is called statelessness.")

**Definition.** Horizontal scaling means running multiple instances of the same backend code ("adding different machines of the same capacity instead of increasing the capacity of a single machine"). Statelessness means no single instance in that pool holds any data exclusive to itself: "one server one instance one machine in this chain does not contain any kind of data which is exclusive to this server." If instance D holds data that instance A or C can't see, "our horizontal scaling will not work as expected and we will see weird errors pop up in our entire stack." This is why horizontal scaling, unlike vertical scaling — which "only means we go to our infrastructure management dashboard and we just add more capacity and more CPU cores and more memory to our instance" — requires re-architecting: "it will affect our code, it will affect our infrastructure and it will affect our entire stack."

The requirement stated plainly: "it does not matter which server the request goes to... The result should always be the same," even if one instance (e.g., "B") is removed — "A combined with C and D should have the exact same behavior."

![Stateful session bug](images/01_stateful-server-sessions.jpg)
*[2:59] Board: four instance boxes "A—B—C—D" with arrows converging into a "data" blob, plus a cloud shape — illustrating the failure mode of a stateful instance (D) holding data the others can't reach.*

**Two worked examples of the fix:**

- **Sessions.** In a stateful auth flow, a user authenticates against instance A, which creates a session and stores it "inside the memory" of A only. The next request lands on instance B (via the load balancer), which has no record of that session: "B throws a 401 error and it says that you have to authenticate first which creates a very confusing a very frustrating user experience." Fix: A should store the session in a shared in-memory store — the transcript repeatedly says "radius," which is **Redis** — "accessible by all the instances," so B can look the session up there instead of in its own memory.
- **File storage.** Same failure pattern: instance A saves an uploaded file to its own local disk/SSD; a later request lands on instance C, which can't see it, and errors. Fix: upload to shared **object storage** — "something like S3 or cloudflare R2" (or an on-prem equivalent) — accessible by every instance.

![Stateless servers with shared Redis](images/02_stateless-servers-shared-redis-session.jpg)
*[6:49] Board: instance boxes "A / B / C" ringed together with an "Ad[d]?" note and a "Redis" bubble (captioned as "radius" in the raw ASR) — the corrected architecture where session state lives outside any single instance.*

**Generalized rule:** "for in-memory database you should use something like radius [Redis]. for file uploads S3 or any kind of blob storage. Same way for databases instead of using something like SQLite and saving the DB file in your own server you should use something like centralized SQLite or posgress [Postgres] or RDS." The thumb rule: "if you're using horizontal scaling make sure that no piece of information it's stored in a single instance and always think about the statelessness property of your whole architecture."

---

## 2. Load Balancers & Algorithms [9:11 – 27:47]

Framed as "one of the very important and one of the mandatory components of a horizontal scaling architecture... without a load balancer the setup of horizontal scaling is almost impossible." All client requests go to the load balancer (LB) instead of hitting server instances directly; the LB forwards each request per some routing logic, gets the response back, and returns it over the same HTTP connection. "The important part is... the load balancer algorithm" — the logic that decides which instance gets the next request.

![Load balancer intro](images/03_load-balancer-intro.jpg)
*[10:58] Board: "Load balancer" title, users → Internet → LB → three server boxes A/B/C — the basic LB position in the request path.*

### Round robin
Requests are sent in strict rotating order: first to A, then B, then C, then back to A, and so on. Works best when requests are roughly uniform in cost and servers have equal capacity. Breaks down with **mixed request costs**: a cheap "request type one" (e.g., a simple `select` for a user profile, ~200–300ms) alongside an expensive "request type two" — the external-service example named is "something like elastic search or you're sending an email" — followed by a heavy write against a large indexed table, totaling ~2 seconds. Round robin has no awareness of this and can blindly stack multiple expensive requests onto the same server, risking a crash: "there is a chance that this particular server will eventually crash if a skew like this happens in our request traffic."

![Round robin algorithm](images/04_lb-algorithm-round-robin.jpg)
*[13:28] Board: "LB Algorithm — (1) Round Robin" with LB fanning out to A→2, B→2, C→2 — the strict rotation pattern.*

### Weighted round robin
Same rotation, but servers with more capacity get proportionally more requests. Example given: server A has 8GB RAM / 4 cores vs. B and C at 4GB / 2 cores each — configure the LB so "it sends twice as many requests to server A as compared to the other servers" (in an 8-request burst: 2 to A, 1 to B, 1 to C, repeating).

![Weighted round robin](images/05_lb-algorithm-weighted-round-robin.jpg)
*[16:07] Board: "Weighted" title over an LB box routing to A/B/C — the capacity-proportional variant of round robin.*

### Least connections
"A little smarter": the LB tracks each server's **active connection count** (an HTTP/TCP connection stays open for the duration the server is processing that request) and routes the next request to whichever server currently holds the fewest active connections. Walkthrough: request 1 (heavy, 2s) goes to A; requests 2 and 3 (light, ~200ms) go to B and C since they start empty; by the time request 4 arrives, B or C has already finished and dropped to zero connections, so request 4 goes there instead of piling onto the still-busy A. Caveat noted on the "active connection" model itself: it's described for plain HTTP/1.1, where "the server will send the response back and the connection will be closed" — with HTTP/2 or HTTP/3, "the connection closing, the connection multiplexing... logic will be different," since those protocols can multiplex multiple requests over one connection. A **weighted least connections** variant also exists, layering capacity-awareness on top (same 8GB/4-core vs. 4GB/2-core example).

![Least connections algorithm](images/06_lb-algorithm-least-connections.jpg)
*[20:47] Board: "Least connections" title, servers numbered by current connection count (1, 2, 2) with a "2 sec" heavy-request annotation and "HTTP 1.1" note.*

Other algorithms named briefly: **least response time** (favor servers historically returning faster responses) and **resource-based routing** (favor servers with lower current CPU/RAM usage).

### Server failure and health checks
Question posed: what happens if server A crashes while the LB is still using round robin or least connections? Every request still routed to A fails — "every request that goes to the server A or the server instance A the request will obviously fail. The client will get something like 502 or 503" — and because round robin keeps rotating, the *same* users can hit the dead server again on their next request, "which can quickly become a very frustrating user experience."

![Server crash without health checks](images/07_lb-server-crash-no-healthcheck.jpg)
*[23:06] Board: "RR" (round robin, crossed out) and "LC" (least connections, circled) on the left; LB box; on the right, server "A" struck through with a red X, next to boxes for B and C — depicting a dead instance still being routed to.*

**Fix: health checks.** The LB sends its own lightweight test request (e.g., a GET) to every server on a fixed interval ("let's say every second"), expecting a 200-series response. This is cheap ("no kind of heavy operation happens here"). The moment a server fails to return 200 — e.g., it returns something like a 502 — the LB immediately **blacklists** it: no more real user traffic is routed there. The LB keeps pinging the blacklisted instance in the background, and the instant it returns 200 again, it's removed from the blacklist and rejoins normal routing.

![Health-check probe, blacklist, recovery](images/08_lb-health-check-probe-blacklist-recovery.jpg)
*[26:16] Board: "Health[checks]" title; LB sends GET probes (orange, "1GET"); server "A" crossed out in pink next to a circled "502"; blue arrows redirect traffic to B and C; a circled "200" at the bottom marks the recovery response that lifts the blacklist.*

Closing note: "that's pretty much all about load balancers and horizontal scaling that I wanted to talk about... it's good to know what are the components that play an important role while you are thinking about scaling your backends."

---

## 3. Database Scaling: Read Replicas & Sharding [27:47 – 51:22]

Once state is externalized, application/server scaling is straightforward — but "the part that becomes a little difficult to scale... is your database, which is a stateful part of your architecture," because databases can't simply be duplicated: data volume and **consistency** across copies both have to be managed.

![Database Scaling title](images/09_database-scaling-title.jpg)
*[29:35] Board: "Database scaling" title with an arrow, next to a small database-icon sketch — the section's opening card.*

### Read replicas
Architecture: one **primary** (a.k.a. master/parent) instance takes all writes; multiple **read replicas** (secondary/child/slave) hold copies of the same data but serve reads only ("you can only read data from these instances. You cannot write data back to these instances"). Replicas are typically distributed geographically (example: primary in the US, replicas in India, China, Japan) to serve nearby users faster. Two benefits: **lower load** on the primary and **lower latency** for regional users. The read-traffic share is estimated as "primarily 90% or let's say even if you are being conservative 70%" of requests — offloading that share to replicas drops the primary's load down to roughly the remaining 30% that are writes — "we were able to scale our databases linearly." Most modern databases have this replication built in natively: "posgress [Postgres] MySQL SQLite... they have native features to support replication."

![Read-replica routing diagram](images/10_read-replicas-routing.jpg)
*[36:44] Board: a green "Primary" DB box connected to three replica boxes (regions marked India / US / a third), with "70%" noted, a write path "Sel[ect] A→AB," and "(1) Low lat[ency] in US (2) Latency" listed below — the replica topology and its two benefits.*

**Consistency trade-off (replication lag).** Worked example: a user in India updates their name (write → primary, in the US). They immediately refresh the page, firing a read request that lands on a nearby read replica. If that happens before the primary's update has propagated — the propagation delay is called **replication lag**, estimated here at "200 milliseconds or 300 milliseconds," and bounded by the physical distance between the two servers, since (per the speaker) "we cannot beat that. We cannot beat physics" — the replica serves the *stale* name. Framed as especially dangerous for "a more sensitive operation something like payment related operation or invoice related operation."

**Mitigations mentioned:**
1. Route any read that immediately follows a write on the same entity to the **primary** instead of a replica.
2. Track replication lag and **delay/block** the read until propagation is expected to be complete.
3. Architect the front end to add "some amount of planned latency" (e.g., wait 300ms) before firing the follow-up GET.

The section closes by noting every one of these is a **distributed-systems trade-off**, usually about consistency, and that managed providers (RDS, "Google Cloud SQL") make configuring replicas "a few configuration flags or a couple of toggles" — you don't implement the replication algorithm yourself, but you do need to understand the concepts to configure things correctly.

![Replica routing / consistency diagram](images/11_replica-routing-diagram.jpg)
*[41:34] Board: three numbered circles ("1," "2," "3") linked by arrows under a "Rout[e]" label — sketching the read-routing decision (primary vs. replica) discussed above.*

### Sharding (partitioning)
Motivating example: an e-commerce application "something like Amazon, Flipkart or whatever" with an `orders` table holding billions of rows. A query like `select * from orders where user_id = 5` gets slow purely from row volume, even with an index — that's problem 1. Problem 2 is that you can't add "more instances" of a single overloaded table the way you scale stateless servers. **Sharding** solves both: physically divide the table across multiple database instances by a **shard key**. Worked example: split an `orders` table into two physical instances by order date — instance 1 holds January–June, instance 2 holds June–December (illustrated with a simplified "10-row" table standing in for billions of rows). A routing layer decides, before querying, which shard holds the requested data.

![Sharding by date — instance split](images/12_sharding-by-date-example.jpg)
*[46:33] Board: "Orders" bar-style chart with a scale from 1 to 10 and two bands labeled "Jan–Jun" and "Jun–Dec" — the date-based shard split (each half is a separate physical database instance).*

![Sharding recap — continuation](images/13_sharding-by-date-continued.jpg)
*[47:43] Board: the same Jan–Jun / Jun–Dec sharding chart, with an additional database-instance shape added — a moment later in the same explanation, reinforcing that each date range is its own physical DB.*

Finer-grained sharding is possible too (e.g., one shard per month) — "in your backend in your database routing layer, you can decide... which particular shard holds this data and you send the request to that particular shard."

![Sharding/replication recap](images/14_sharding-replication-distribution-recap.jpg)
*[50:02] Board: a green loop labeled "sharding, replicat[e], dist[ribute]" over a circled note reading "AWS(?) H..." — a recap moment naming the two core database-scaling concepts (replication and sharding) together.*

### Modern distributed databases
Named as the current (Dec 2025) trend: **PlanetScale** ("uses [Vitess] behind the scenes which is primarily MySQL based"), **Neon** (Postgres, "purely written in rust," "considered as a serverless database"), **CockroachDB**, and **Yugabyte** — these providers handle sharding, replication, and distributed transactions automatically. Realistic guidance for working engineers: "it is never recommended... that you roll out your own database infrastructure" unless you have deep expertise — instead, pick a managed provider by features/pricing/team preference and configure backups, replica regions, and sharding through their console, understanding the concepts without personally implementing the mechanics.

---

## 4. Content Delivery Networks (CDNs) [51:22 – 65:03]

Framed as "another layer of caching" beyond in-datacenter caching — one operating at a **global/geographic** level. (The speaker notes a separate, deeper video exists specifically on CDNs, in the context of how platforms like Vercel work.)

**Why CDNs matter: the speed-of-light constraint.** Light travels at "around 200,000 kilometer per second through fiber optic cables" — a hard physical ceiling ("we cannot beat physics"). For a request traveling Tokyo ↔ US-East-1 (North Virginia) — roughly 20,000 km round trip — the floor latency is "roughly around 100 milliseconds," no matter how much the backend is optimized. On top of that raw travel time, the request still incurs: routing + a **deserialization** step that converts the raw HTTP message into the backend language's native data structure — "if it is something like NodeJS, it'll become a JavaScript object from the JSON. And... if it's a go programming based back end, it will become a strct" (ASR typo for "struct") — then a DB query (50–100ms even in the best case of server+DB co-located), and possibly an external API call (~200ms) — pushing the realistic total to "somewhere close to 500 to 800 millconds."

![CDN latency: distance example](images/15_cdn-latency-distance-example.jpg)
*[55:12] Board: "Tokyo," "20,000 km," "100 ms" and "handle[r]" annotated near a server-shape icon — the Tokyo↔Virginia physical-distance/latency-floor example.*

**The fix:** place CDN **edge locations / points of presence (PoPs)** physically near users (e.g., in Tokyo). Instead of a 20,000km round trip, the request now travels "something like 100 to 200 km," dropping latency from ~100ms to "2 to 3 millconds" — "even though from human perceived time 100 millconds in 2 3 mconds does not make a lot of difference... since we are talking about scaling and performance this is a huge difference." A second benefit: distributing load across many regional PoPs means the primary origin server "gets 50% less amount of traffic roughly speaking," reducing how often you need to scale it.

![CDN latency/load diagram](images/16_cdn-latency-load-diagram.jpg)
*[58:01] Board: "Tokyo" boxed with a "100–200 [km]" note, and a circled "100 m[s]" / "2–3 m[s]" comparison plus numbered "(1) latency (2) load" — the two CDN wins side by side.*

**What gets cached:**
1. **Static content** — JS/CSS bundles, HTML, images, videos, fonts: "these kinds of contents, they don't change as often." SPA front-end bundles are the canonical example.
2. **API responses** that don't change often (e.g., a product catalog). Cache invalidation ("purging") is handled via tagging — Cloudflare CDN is cited as an example provider offering tag-based purge (e.g., tag content by user ID, purge all of a user's cached blog posts on new upload).
3. **Security** — CDNs as a DDoS mitigation layer. A DDoS scenario is described concretely: an attacker controlling "around 20,000 bots" floods a server past its resource limits, either crashing it outright or (if auto-scaled) running up a bill — "you will like $50,000 for one day." Placing a CDN like Cloudflare in front absorbs and detects this traffic (e.g., triggering CAPTCHAs for suspicious clients) across its much larger distributed footprint.

![Static vs. dynamic/API content](images/17_cdn-static-vs-dynamic-content.jpg)
*[61:01] Board: "Cloudfront — (1) Static: CSS, HTML, Img, Vide[o], fonts (2) API: Dynamic — Predict, Purge" — the static-content vs. cacheable-API-response distinction.*

![CDN + CAPTCHA example](images/18_cdn-captcha-noncacheable-example.jpg)
*[64:20] Board: a heavily circled "Cloudfr[ont]" label above "Captcha," with two server-shape icons connected by arrows — illustrating the DDoS-mitigation/CAPTCHA-challenge use case discussed just before this frame.*

---

## 5. Edge Computing [65:03 – 73:25]

Distinguishes two similar-sounding terms. **Edge nodes** historically just meant "CDN nodes... at the edge of the network" (placed in collaboration with ISPs, at the first point of contact for a user's request) — purely serving static files with no processing: "You request the exact file, the name of the file and the CDN sends it back. It does not think about it at all."

**Edge computing** means *processing* happens at that same edge-node layer before a response is sent — not just file serving.

![Edge computing: Tokyo → CDN → ISP](images/19_edge-computing-tokyo-cdn-isp.jpg)
*[67:30] Board: "Tokyo" connected via arrows to a "CDN" box and an "ISP" label — sketching where edge nodes sit relative to a user's ISP and the CDN layer.*

**Canonical example: authentication.** Instead of sending a session-cookie check all the way to the primary US server (≈100ms round trip just to potentially return a 401), the edge node performs the same session-validity check locally and can reject in "2 to 3 millconds" — "your server was not disturbed with a lot of unauthorized based requests." Only authorized requests are forwarded onward, cutting unnecessary traffic to the origin. A second example: **localization** — an edge node reading the `Accept-Language`/browser-language header can serve a Japanese version of a page directly, without a round trip to origin.

![Edge computing: airport/customs analogy](images/20_edge-computing-airport-analogy.jpg)
*[72:09] Board: "Tokyo →" leading into an "Air[port] HCT" sketch with connected boxes — an analogy diagram for the edge-node checkpoint role (illustrating localized, fast checks before the request proceeds further).*

Edge nodes will always outnumber primary data centers, precisely because of how each is built: primary data centers "require a lot of resources... a lot of geographic strategy and a lot of investment both financially and operationally," whereas edge/CDN nodes are built in collaboration with ISPs — e.g., a user's own internet provider, named examples being Indian ISPs "a company like Etel or a company like ACT" — piggybacking on infrastructure that already exists for routing traffic.

**Why not put everything at the edge?** Two hard constraints:
1. **Resource limits.** Edge infrastructure runs on this ISP-partnered hardware, not full data centers — "instead of having like 8 GB of RAM or 16 GB of RAM they'll have something like 1 GB of or one core CPU."
2. **Runtime constraints.** The flagship example, **Cloudflare Workers**, runs on **V8 isolates** (Chrome's JS runtime) and explicitly "cannot interact with your file system... cannot do things like TCP protocols etc." — i.e., no arbitrary general-purpose computation.

Conclusion: edge nodes and primary servers work *together* — edge handles auth checks, customization, and routing decisions; primary servers remain necessary for everything else. "They cannot completely replace our primary servers as of now."

---

## 6. Asynchronous Processing & Background Jobs [73:25 – 90:43]

Framed as a technique adopted for reducing **perceived** latency — and unlike horizontal scaling, which is something you go for "at a particular threshold" (the example given: "we have crossed 10,000 users, 50,000 users. When vertical scaling does not make any sense, we go for horizontal scaling"), async processing is something to reach for "at the start of our application" because the benefits are so immediate.

**Baseline:** a normal synchronous request (e.g., updating a user's name) must wait for the DB write to fully succeed before returning a 200 — "we cannot tell the user that okay your username has been updated before the database response is successful."

**But some operations don't need synchronous *behavior* (not to be confused with synchronous *processing*)** — the user doesn't need to see the result instantly.

![Async processing — intro diagram](images/21_async-processing-intro-diagram.jpg)
*[75:09] Board: "Asynchronous processing" title over an "A → B" circle-and-arrow diagram with a server box and a return arrow — the generic producer→queue→server shape used to introduce the pattern.*

### Example 1: inviting a team member
Motivating context: SaaS workspace/team-invite functionality, "if you have used a software like Jira or notion or pretty much all the SAS applications" that let you add teammates to a shared workspace. Flow: user submits an invite email → server validates + writes an `invites`/`team_members` row (status "pending") — call this the fast, synchronous part (~50–80ms, "max to max 100 millconds") — then the server must call an **external email provider** (Mailchimp/SendGrid/Resend) to actually send the invite, which the speaker estimates at "200 to 300 millconds." Combined, the naive synchronous flow costs the user "400 millconds" before seeing a success toast.

**Async fix:** after the fast DB write, send the 200 response immediately (cutting perceived latency from 400ms to ~100ms), and push the "send email" work as a job into a **queue** (Redis-backed queue or RabbitMQ named as the two most popular options; Kafka also mentioned for event-based processing). A **consumer/worker** — which can run in the same codebase or be scaled/deployed independently — later pulls the job off the queue and performs it. "For our users they do not need to know all that... this is not a kind of operation that the user needs to see the result of instantly."

![Async: invite/item/pending example](images/22_async-invite-item-pending-example.jpg)
*[78:58] Board: "Invite" circled, connected to an "item / pending" table sketch and a "mail Serv[er] / Rev[iew]" note on the right — the invite-flow entities (pending-status row → outbound email job) discussed above.*

![Async: consumer/worker + queue](images/23_async-consumer-worker-queue.jpg)
*[82:58] Board: "Consumer / worker" circled, with "Send email" boxed above and a "Queue" box beneath, arrows showing the producer→queue→worker→email-provider flow.*

### Example 2: video processing (YouTube)
After a video finishes uploading, the tab can be closed — YouTube "pushes a number of tasks into the queue": generate thumbnails, encode to HD, generate subtitles, etc., "maybe parallelly, maybe in sequence." These can take 10–20+ minutes and users are not expected to wait synchronously for any of it.

![Async: video processing example](images/24_async-video-processing-example.jpg)
*[83:47] Board: "Video processing" label with a small server/file icon and a "Queue" note carried over from the previous board — the upload-then-background-encode example.*

### Example 3: account deletion — the biggest concrete number in the section
Naive synchronous approach: a "delete account" click triggers a DB **transaction** deleting rows across ~7–8 related tables (categories → calendar schedules → to-dos → profile → users, respecting foreign-key order). At scale ("a million tasks created... each table has a million rows"), each table deletion is estimated at "somewhere around 5 milliseconds," so 8 tables ≈ 4 seconds, plus business-logic overhead brings the **total round trip to around 8 seconds** — "the user after clicking on delete account they saw the spinner for 8 seconds," called "obviously a very bad user experience."

**Async fix:** do only a fast existence/auth check synchronously (**50 to 80 millconds**), respond immediately ("your account is deleted"), and push a `delete_user` job (with the user ID) into the queue for a consumer to execute in the background — "it does not matter whether it takes 5 seconds or 10 second or 30 seconds because your user is not waiting for that response."

![Async: delete-account cascading deletes](images/25_async-delete-account-cascading-deletes.jpg)
*[87:07] Board: an "Op[eration] — DELETE" table sketch listing "Todos," a category field, "profile," and "co[mment]," next to a circled "Users" node — the multi-table cascading-delete example (the "50 to 80 millconds" fast-path auth-check figure is spoken just after this board state, over the next candidate frame).*

**Tooling named:** a managed Redis instance (or **Upstash** — transcribed "opt stash" — called out as "a very good radius instance"), and for Node.js, **BullMQ** ("a very famous background job based library" built on Redis), which handles "error handling, rate limiting and all the things that you expect from a production grade robust queue."

**Rule of thumb for what to offload:** "sending emails, sending notifications, deleting user data, video uploads, image uploads" — anything where "the user does not expect to see the response immediately."

---

## 7. Microservices vs. Monolith [90:43 – 104:09]

Starting point: a **monolith** is "a single deployable unit" — every feature (auth, orders, notifications, payments, webhooks) lives in one codebase, deployed and run as one process (or multiple identical processes if horizontally scaled). Monoliths are praised as simple to develop, test, and deploy — "all your code lives in one place in your one codebase, one GitHub repository."

**Key reframe:** microservices are not primarily a *machine-performance* solution — "microservices are more about scaling your team... scaling your human interaction. It's not really about scaling your machine's performance." The stated prerequisite before even considering microservices: a **large team**, "more than 100 or 200 developers working on the same application."

**Three problems with monoliths that motivate splitting:**
1. **Deployment coupling** — one team's ready-to-ship change can be blocked behind another team's in-progress, not-yet-ready change sitting in the same main branch/deployable unit. Feature flags and disciplined branch hygiene mitigate this at smaller scale — in a startup of "10 15 or 30 developers... pretty much everybody knows what everybody is working on" — but the problem resurfaces once a team reaches "500 developers or thousand developers."
2. **Independent scaling** — a monolith must be scaled as a whole even though, e.g., a lightweight notifications module and a resource-heavy payments/order-processing module have very different resource needs: "we cannot scale independent modules."
3. **Tech-stack flexibility** — example: a blogging platform (Medium/Hashnode/dev.to-style) needs Node/Python for markdown-parsing library ecosystems, but a CPU-bound image-manipulation module is "500 millconds" in Python/Node vs. "50 mconds" in Go/Rust — a single deployable unit can't mix runtimes; microservices can.

![Microservices motivations: scaling + tech stack](images/26_microservices-vs-monolith-scalability-techstack.jpg)
*[99:05] Board: numbered points "(2) Scal[ability]" and "Tech stack" with a "Blog" example noted top-right, plus tangled loop sketches — the independent-scaling and tech-stack-flexibility motivations, with the blog/markdown example used for the latter.*

**Trade-offs (why not default to microservices):**
1. **Network.** What used to be an in-process function call becomes a real network call (HTTP or gRPC) between services — introducing latency and **failure modes** that must be explicitly handled (retries, timeouts).
2. **Distributed debugging.** Tracing one request across four+ services (load balancer → routing → order service → payment service → notification service) means checking logs across all of them — motivating **distributed tracing** tooling.
3. **Data consistency.** Each service typically owns its own database, reintroducing the replication-lag/consistency problem discussed in the database-scaling section, now *between services*.

![Microservices network/failure diagram](images/27_microservices-architecture-diagram.jpg)
*[102:15] Board: "(1) Netw[ork]" title with "func[tion]" and "fa[ilure]" / "time[out]" annotations over a tangle of interconnected service boxes — the network-call, failure-handling, and timeout complexity microservices introduce.*

**Decision criteria** given for when microservices are actually worth it: a large team with clear organizational boundaries, genuinely different per-service scaling needs, and genuinely different technology requirements per component. Absent "clear answers for all these questions" — team size, technology requirements, deployment velocity — "going for a micros[ervice] based architecture is typically not worth it."

---

## 8. Serverless Computing [104:09 – 130:47]

(The speaker again flags a dedicated, deeper playlist on serverless computing and points there for more depth; this section covers the "intuition.")

**Traditional model first, for contrast:** provision "some kind of VM inless EC2 or whatever cloud you're using" (ASR garble of "like EC2") with an OS (e.g., Ubuntu), install your stack (Nginx, Docker, etc.), configure it to build/run your code, and manage it for its whole lifetime — "this whole process... has been working for decades," and you always know exactly what capacity you have.

![Serverless platforms / traditional server contrast](images/28_serverless-platforms-overview.jpg)
*[105:54] Board: "Vercel / Netlify / Cl[oudflare]" and "Serverless" titles, next to an "OS" bubble with "Ubuntu" circled, a VM-shaped box, and partial "S..." / "Do[cker]..." labels — contrasting serverless platforms against the traditional provision-a-VM-with-an-OS model.*

**Problems with the traditional (always-on) model:**
- **Capacity planning is a prediction problem.** Under-provision and a traffic spike causes crashes/slowness and lost users; over-provision (e.g., 32GB RAM when 8GB would do) and you pay for unused capacity — concretely, "$5,000" for a week of an oversized instance vs. "$500" for the right-sized one.
- **Autoscaling helps but has its own limits:** (1) **boot time** — spinning up a new instance means booting an OS and configuring the app, "a few seconds to a few minutes," which may be too slow for a sudden spike; (2) **min/max caps** — set max too low (example given: capped "after 10 instances you set in your autoscaling infra that you cannot scale beyond 10 instances") and you're capped (underprovisioning again); set it too high ("the maximum as thousand") and a genuine Black-Friday spike or an attack can push you to "500 or 600" instances, running up "$100,000 in one day"; (3) **reactiveness** — autoscaling only reacts after crossing a usage threshold (e.g., 70% memory), so by the time a new instance comes online you may already be overloaded.
- **Always-on cost floor.** Even with autoscaling, there's a minimum number of always-running instances (or, for a single machine, its base configuration) that you pay for 24/7 regardless of whether traffic is zero or high.

![Serverless cold-start boot timeline](images/29_serverless-cold-start-boot-timeline.jpg)
*[112:43] Board: "(1) Time — Boot OS, Gen[erate]... (2) Limits — min / max" — drawn during the autoscaling-limits discussion: the boot-up delay for a new instance (OS boot + app configuration) and the min/max-instance caps that bound autoscaling.*

**What serverless actually changes:** you stop managing machines/OS/capacity entirely — the only two things you provide are **code** ("functions") and the **events** that trigger them. An **API gateway** sits in front, mapping routes to function invocations. On the first request needing a given function, the provider spins up an instance to run it (or reuses a warm one from a short-lived pool); afterward, the instance may live "a few seconds... 3 5 seconds or 30 seconds" before being torn down or pooled. **Pricing** follows the same shape: you pay only for actual execution time (CPU/memory-time consumed while handling a request), not 24/7 uptime.

![Serverless architecture diagram](images/30_serverless-architecture-diagram.jpg)
*[119:02] Board: interlocking green boxes and arrows sketching the API-gateway → function-invocation → response path described above.*

### The catch: cold starts
Because there's no pre-assigned machine, the **first** request after a function has been idle must wait for a brand-new instance to spin up — this delay is the **cold start**, "always been the number one problem of using serverless technologies."

**Mitigations discussed:**
1. **Keep-warm pings** — automated periodic requests to keep an instance alive — but overusing this "completely defeats the problem of serverless again" (you're back to paying 24/7).
2. **Lower-cold-start runtimes**, targeting the two biggest cold-start contributors:
   - *OS/VM boot time* — solved industry-wide by a "new VM technology... called as KVM technology called firecrackers" — i.e., **Firecracker**, AWS Lambda's KVM-based micro-VM technology (the transcript garbles the name as "firecrackers").
   - *Language runtime* — interpreted languages (JS, Python — no compile step) start faster than compiled/JVM-based languages. **Cloudflare Workers** combines V8 isolates (claimed "0 to 1 millconds" to boot) with JavaScript for an overall cold start "around 5 millconds."

![Serverless cold-start diagram](images/31_serverless-cold-start-diagram.jpg)
*[121:32] Board: "(1) Cold-start" labeled over an arrow pointing into a stack of dashed/queued boxes — a second pass at illustrating the cold-start delay before a request can be served.*

### Other serverless limits
- **Execution time limits** — e.g., "list [AWS] lambda functions they can run for at least like 15 minutes" as a cap, meaning long-running HTTP calls (30 minutes) will fail partway.
- **Statelessness is forced, not optional.** Traditional stateful behaviors — held-open TCP connections to a database, WebSocket connections — don't map cleanly onto serverless, since the underlying machine is torn down/replaced every few seconds/executions: "our architecture when it comes to serless is primarily stateless."

![Serverless limits: statelessness/TCP](images/32_serverless-limits-stateless-tcp.jpg)
*[126:21] Board: "(2) Limits — Stateless[ness]" with a "TCP" note and connected server/database icon shapes — the forced-statelessness constraint (no long-lived DB/TCP connections) in a serverless runtime.*

![Serverless: latency vs. DB](images/33_serverless-latency-db-diagram.jpg)
*[127:41] Board: "Latency" circled with a "Lon[g]" note beside a "DB" cylinder icon — a brief aside on latency-sensitive database access under serverless constraints.*

### When (not) to use serverless
**Avoid it for:** latency-sensitive applications (banking/payments — "you cannot afford any amount of latency"), long-running procedures (long HTTP calls, WebSocket connections), and workloads needing many persistent database connections.

**Good fits:** specific, irregular operations — video/image processing (don't pay 24/7 for infrastructure you only need occasionally), and event-triggered workflows (new queue message, file upload, database change). Overall verdict: "currently the industry is somewhat overhyped when it comes to serverless. It is definitely a powerful tool for very specific use cases but... not a universal replacement for servers."

---

## 9. Key Takeaways & Mental Models [130:47 – 138:10]

Closing synthesis across **both** Part 1 and Part 2 ("we have covered a lot of topics in both of these videos"), offered as reusable mental models rather than a technique checklist:

1. **Always start with a problem, not a solution.** Before reaching for any technique in either video, first *measure* whether your system is actually slow, and specifically where — using observability: traces, metrics, logs, and load/performance testing. "Unless you know the specific answers... you should not opt for them because when we do that that's what we call as premature optimization." Suggested tooling: **Prometheus + Grafana** for a custom/self-hosted setup, or a managed service like **New Relic**.

![Mental model: Problem → Measure → Solution](images/34_mental-model-problem-measure-solution.jpg)
*[131:21] Board: "(1) Problem," "Measure[ment]," and "Sol[ution]" circled and connected with arrows — the problem-first, measure-before-solving sequencing.*

2. **Always prefer simple solutions.** Microservices and Kubernetes are given as the two recurring examples of *not* simple: reach for them "only [when] you have no choices left and... you definitely need this particular tool." A large single server (vertical scaling) is simpler than horizontal scaling from day one; proper indexing is simpler than fronting every query with a Redis cache; a monolith is simpler than microservices. "Complexity has costs... every component that you add to a system is another component that can fail... another component that you have to monitor."

3. **Scale for the problems you have, not the problems you might have.** "You do not need to build for a million users on your first day of development... you probably will not ever reach a million users. Most platforms do not make it." Build with reasonable headroom, then let real, measured bottlenecks (via observability) guide what to fix next — generic advice from "Netflix or Facebook or Google" engineering blogs "might not apply to your specific situation."

4. **Problem and measure — the explicit exception to "prefer simple."** Observability (logs, metrics, traces) is one thing worth building in from day one, even though it feels like extra complexity early on: "measuring your systems... always pays off. You never have to guess where your system's bottleneck is."

5. **Mindset.** Echoing the earlier security video's framing ("security is a mindset"), performance/scaling is described as "an ongoing learning phase... it comes from experience" — built through repeated cycles of building, watching systems struggle, and optimizing based on what actually helps. Closing line on the engineer's real job: "Your job as a backend engineer is not to predict all kinds of problems that can happen, but to build systems that handle problems when they do happen in a graceful manner and to develop skills so that you can measure these things and so that you can diagnose these problems and you can resolve them quickly when they do" — the transcript (and video) end here, mid-sentence, at 138:08 against the ~138:10 total runtime.

![Closing summary: Scale, Measure, Mindset](images/35_key-takeaways-scale-measure-mindset.jpg)
*[137:30] Board (final state of the video): "(3) Scale for the problems you have," "(4) Measure[ment]," "(5) Mindset" — the last three items of the five-point closing mental-model list.*

---

## Key Takeaways (condensed)

- **Statelessness is the precondition for horizontal scaling** — no instance may hold exclusive data; sessions go in a shared Redis-like store, files go in shared object storage (S3), and databases must be centralized, not per-instance SQLite files.
- **Load balancer algorithms trade simplicity for intelligence.** Round robin is simplest but blind to request cost; weighted round robin adds capacity-awareness; least connections (and its weighted variant) adapts to actual in-flight load; least-response-time and resource-based routing go further still. None of these help with a *dead* server without **health checks** — periodic probes that blacklist a non-200-returning instance and restore it once it's healthy again.
- **Databases scale via read replicas (for read load + regional latency) and sharding (for write throughput + row-volume query latency)** — both introduce a consistency trade-off (replication lag) that has to be explicitly designed around (route-to-primary-after-write, delay reads, or accept eventual consistency). Modern distributed databases (PlanetScale, Neon, CockroachDB, Yugabyte) automate this; rolling your own database infrastructure is discouraged without deep expertise.
- **CDNs exist because of the speed of light** — a Tokyo↔US-East round trip has a ~100ms physical floor; placing edge PoPs near users cuts this to single-digit milliseconds and offloads ~50% of origin traffic. Cache static assets, cacheable API responses (with tag-based purging), and use CDN scale as a DDoS shield.
- **Edge computing = processing (not just file serving) at the CDN layer** — ideal for auth/session checks and locale-based customization, but constrained by limited edge hardware (≈1GB RAM/1 core) and restrictive runtimes (e.g., Cloudflare Workers' V8 isolates can't touch the filesystem or raw TCP). Edge nodes augment, not replace, primary servers.
- **Asynchronous processing (queue + worker) is a day-one optimization, not a later-stage scaling technique.** Any operation the user doesn't need confirmed instantly — sending emails/notifications, video/image processing, account deletion — should do a fast synchronous acknowledgment and push the slow part to a Redis/RabbitMQ-backed queue (BullMQ on Node.js is named explicitly). The delete-account example alone shows an 8-second synchronous wait collapsing to ~100ms perceived latency.
- **Microservices solve an organizational problem, not primarily a performance one** — the real prerequisite is a large team (100–200+ engineers) with deployment-coupling, independent-scaling, or tech-stack-diversity needs. The cost is real: network calls (with real failure modes), harder distributed debugging, and per-service data-consistency problems. Default to a monolith unless those specific pressures exist.
- **Serverless removes machine/OS/capacity management entirely** — you provide functions + events; the provider handles instance lifecycle, at the cost of cold starts (mitigated by Firecracker-style micro-VMs and lightweight runtimes like V8 isolates), execution-time limits, and forced statelessness (no long-lived DB/TCP/WebSocket connections). Best for irregular, event-triggered work; wrong for latency-sensitive or long-running workloads.
- **Closing mental models: measure before you solve (avoid premature optimization); prefer simple solutions and treat complexity as a cost that must be justified; scale for the traffic you actually have, not a hypothetical million users; build observability in from day one as the deliberate exception to "keep it simple"; and treat performance/scaling as an ongoing mindset learned from watching real systems under real load, not a one-time checklist.**

---

*Method footer: notes assembled from YouTube auto-captions + chapter markers (yt-dlp), cross-checked against storyboard sprite sheets (ink-mass/board-page segmentation, via `sprite_tools.py ink`) to locate each whiteboard "page" across the full ~138-minute talk, then captured at native 1920×1080 by downloading the source stream (1080p60 video-only track) and extracting exact frames locally with PyAV — no browser session or compositing needed, since the presenter's webcam PiP never occludes the board. 39 candidate peak-ink frames were extracted and reviewed; 4 were dropped as near-duplicate/low-information tail frames immediately preceding an erase, leaving the 35 images embedded above.*
