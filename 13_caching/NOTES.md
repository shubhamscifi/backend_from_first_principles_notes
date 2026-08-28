# 13. Caching, the secret behind it all

**Video:** [13. Caching, the secret behind it all](https://www.youtube.com/watch?v=estH64OkwxU) (YouTube)
**Channel/Speaker:** Sriniously
**Uploaded:** 2025-03-05
**Duration:** 64:22 (3862s)
**Series context:** Part of a "Backend from first principles" playlist. The description reads: *"What is caching? What are some real world examples? Types of caching, at network, hardware and software level. Different component of Redis and other in-memory key-value stores."* The presenter references "the previous video" (disk-based databases) and "the authentication video in this playlist" (session tokens), confirming this is one lecture in a sequential backend-engineering course. No chapter markers were published on the video; the section breakdown below is derived from the talk's own structure and the presenter's own numbered lists drawn on an Excalidraw-style infinite whiteboard.

**A note on the source medium:** the entire video is a screen recording of the presenter drawing on an **Excalidraw** whiteboard (dark background, light-blue ink, a small circular webcam of the presenter fixed in the top-right corner) while narrating. The whiteboard is a continuously-panning canvas — content is rarely erased outright; instead the view scrolls as new material is added, so earlier steps of a diagram often scroll out of frame. Frame timestamps below were chosen to capture the fullest, most legible state of each diagram before it scrolled or was overwritten.

**ASR quirks (see `transcript.md` for the full list):** the auto-captions consistently render "cache/caching" as "cash/cashing/casing"; "Redis" sometimes as "red is"; "Memcached" as "mcast/M cached"; "Valkey" as "V key"; "querying" as "quaring"; "429" as "4 to9". Quotations below use the raw ASR text where quoted verbatim, with these known substitutions understood.

---

## 1. What is caching? (Definition) [0:00 – 1:48]

The presenter opens with two definitions:

- **Simple/one-sentence definition:** *"caching is a mechanism using which we decrease the amount of time and effort it takes to perform some amount of work."*
- **Technical definition:** caching is "keeping a subset of some data" — given a **primary data** store, you keep a **subset** of that data (not the whole thing), chosen based on parameters such as "the uses of the data, the frequency of the uses, and the probability of the next uses time, etc." — in a location that is faster and easier (i.e., cheaper in effort) to access than the primary storage. Put technically: *"caching is a mechanism using which we can decrease the amount of time and the effort it takes to retrieve or to do some kind of operation."*

The presenter stresses that caching is "a huge factor in a lot of high performance applications," particularly ones that need to "track latency in two digit micros or milliseconds."

---

## 2. Real-world example 1: Google Search [1:48 – 5:48]

![Google search caching diagram — search bar and location bubbles feed into "Google", which points via a bell/cache icon to a "Distributed [caching] Unit"](images/img01_google-search-caching_05m38s.jpg)
*[5:38] Whiteboard: "search bar" and "location"/"time" bubbles feeding into "Google" → a bell (cache) icon → "Distributed [Caching] Unit".*

Walkthrough: when a user searches Google (e.g., "what is the weather today"), the query is processed by Google's search engine, which runs "a pretty complex algorithm and workflow" involving **crawling, indexing, and ranking billions and billions of web pages** — a computationally expensive process ("a lot of computing power, a lot of CPU, a lot of memory resources"). Because queries like weather lookups are "searched millions and millions of times every day," Google avoids recomputing results for every request by using **a distributed in-memory caching system**. "Distributed" means the cache servers "are spread across the whole world," not concentrated in one location.

Flow: on a search, the system checks whether the query's result is already cached.
- **Cache hit:** result found in cache → returned "instantly." The presenter defines this as the technical term for finding the data you're looking for in the cache.
- **Cache miss:** result not found → the system runs the normal (expensive) workflow — ranking, sorting, etc. — then **caches the result** so that the same (or another) user's next identical query can be served from cache.

The presenter notes this section is meant to build intuition ("we are just going through some examples to understand the gravity... of caching") before diving into why cache reads are fast compared to "traditional databases like disk based databases," which he says was covered in the previous video.

---

## 3. Real-world example 2: Netflix and CDN edge locations [5:48 – 12:23]

![Netflix streaming-resolution diagram: "movie1 – 1080p", "720p", "vs Netflix" circled, and "CDN" beginning](images/img02_netflix-resolutions_07m37s.jpg)
*[7:37] Whiteboard: "movie1 – 1080p", "720p", "Netflix" circled, "CD[N]" starting — the multi-resolution encoding pipeline.*

Netflix is described as "a huge and a global streaming platform" delivering "different different kinds of content like movies, series and animes." For a single title (example: "movie one"), Netflix runs an **encoding** process that prepares multiple resolutions for different devices/network speeds — the presenter gives **1080p, 720p, and 480p** as example tiers — and dynamically serves "an optimiz[ed] version" depending on the viewer's network speed and device, saving bandwidth and reducing server load.

The harder problem: delivering "hundreds and thousands of terabytes of data to millions of users spread across all over the world" with minimal buffering and without crashing origin servers. Netflix solves this with a **CDN (Content Delivery Network)**.

![World-map diagram: "US" server rack with "CDN" label, and a globe annotated with "edge" locations and datacenter markers "D"](images/img03_cdn-edge-locations-map_09m47s.jpg)
*[9:47] Whiteboard: US-based originating server racks, a world map circled and labeled "edge", with "D" markers for edge/datacenter locations around the globe.*

Mechanics described: Netflix has its own **originating servers** (example: based in the US) holding the actual movie files. Beyond that, it places servers at **edge locations** distributed globally — chosen based on available infrastructure and network connectivity — so that user requests are served from a nearby edge server rather than the (possibly distant) origin. This minimizes latency: a US-based user hitting a US edge server sees low latency; a user "from India," geographically far from the origin, benefits the same way from a nearby edge node instead of crossing the world to the origin.

The presenter generalizes: CDNs / edge networks are used broadly — "not just Netflix" — for video, images, and web pages (static assets like JavaScript, HTML, CSS). He explicitly calls out **Vercel**: "when you use a platform like versel they also have an edge Network like this," so a request to a Vercel-deployed frontend is served from "the closest region... server" instead of the originating server.

Circling back to the definition of caching: Netflix "takes some data, a subset of the data" — not the whole catalog — to each edge location, because caching everything everywhere "would incur a lot of cost." Netflix uses "a lot of algorithms, machine learning algorithms" and "trend analysis" to decide what subset of content to cache per region. The presenter reiterates that disk-based/secondary storage is "relatively cheaper" and has "a lot of capacity," which is why not everything is cached in the (expensive, capacity-limited) cache layer.

---

## 4. Real-world example 3: X (Twitter) trending topics [12:23 – 17:23]

![Trending-topics Venn diagram: "Trending" pointing to circled "Caches", "Computation", "Data", "minutes", and "Redis"](images/img04_twitter-trending-topics_16m55s.jpg)
*[16:55] Whiteboard: "Trending" with circled bubbles "Caches", "Computation", "Data", "minutes", "Redis" — the presenter's summary of why/how trends are cached.*

Third example: **X, previously known as Twitter** — the presenter notes the same reasoning generalizes to Facebook, LinkedIn, or YouTube. X has a "trending topics" section. Determining trends requires "analyzing millions and millions of Tweets in real time," extracting patterns, using "machine learning based algorithms," GPUs, and "a lot of infrastructure," processing "terabytes and terabytes of data."

Because recomputing this per user request would be catastrophic ("the server will crash in minutes or seconds" if even half of billions of users triggered the computation), X caches the result. As a rough, illustrative estimate (the presenter is explicit this is not X's real internal figure — *"we cannot know what is the exact algorithm or what is the exact duration"*), he says: *"taking a rough estimation for the sake of this example, every few minutes... Twitter takes all these data from different different regions and it executes different different algorithms"* (ML/trend-detection algorithms) and stores the result "in an inmemory cash" — naming **Redis** as a famous example of such a store. Subsequent user requests read the precomputed trends from cache instead of recomputing, which is why opening the app shows trends "instantly."

Why this is safe to cache: a trend (example given: an ongoing election in a country) "is not something which is subject to change in... seconds or minutes" — it typically persists "a couple of hours or a couple of days," so serving slightly-stale cached data is an acceptable tradeoff.

**Pattern identified across all three examples:** caching is reached for whenever avoiding (a) repeated heavy computation, or (b) sending/re-fetching large amounts of data, matters — "these are the two scenarios... the common two scenarios when caching comes into play."

---

## 5. Three levels of caching (transition) [17:23 – 19:04]

Having established caching's importance, the presenter scopes the rest of the talk to what a **backend engineer** deals with day to day, explicitly declining to cover every possible caching context ("Hardware to Software to browsers etc... it's going to take a lot of time"). He defines three levels that a backend engineer will "notice... more frequently":

1. **Network** level
2. **Hardware** level
3. **Software** level — he clarifies this is not *purely* software: "software based caching also uses Hardware based caching to provide the performance," but it's called software-based because you interact with it "through some kind of Library, some kind of software."

---

## 6. Network-level caching: CDN deep dive [19:04 – 26:20]

Within network-level caching, the two major use cases named are **CDN** and **DNS**.

### CDN mechanics, step by step

![Detailed CDN workflow: "Cache" circled, numbered edge-server icons, "PoP", "DNS", "ip" annotations](images/img05_cdn-workflow-pop-dns_23m53s.jpg)
*[23:53] Whiteboard: the numbered CDN request flow — cached content types ("image, video, web[page]"), edge servers, a router/DNS icon, "PoP", "DNS", "ip".*

CDNs "cache content on servers that are geographically... closer to the end users" — these are the **edge nodes / edge servers / edge computing** referenced earlier. High-level flow:

1. A user requests a resource (image, video, or web page) by entering a URL in the browser.
2. The browser sends a **DNS query** to resolve the domain name into an IP address.
3. The **CDN's DNS system routes the request to the nearest PoP** ("point of presence") — defined as "just a collection of multiple Edge servers for a particular region."
4. Routing depends on multiple parameters: the user's **geographic location** and **network conditions** (e.g., a user with a poor connection might be routed to a PoP/edge server holding a lower-quality/resolution version of the content — the presenter's rough example: a PoP that "only has 1080 pixel formats" versus one with lower-quality formats). Worked example: "if a user in New York requests a particular resource... the CDN system will direct the request to your po[P] near New York."
5. At the PoP, the edge server checks whether the requested content is already cached:
   - **Cache hit:** serve directly — "it is the happy path."
   - **Cache miss:** the edge server fetches the resource from the **originating server** (example: origin in the US, user in India) and then serves it. The presenter is explicit the cache holds a real copy, "not a fake resource."
6. CDNs also use **TTL (time to live)** to decide how long to keep cached content before treating it as stale — *"this content should only be cached for the next few hours because after that it might have a new version or there might be Regional changes."* After the TTL expires, the next request triggers a fresh fetch from the origin with a new TTL.

---

## 7. Network-level caching: DNS deep dive [26:20 – 35:00]

The second network-level use case: **DNS query caching**, walked through via a worked example (user types `example.com` and hits enter).

![DNS steps 1–2: recursive resolver, ISP/Google/Cloudflare, local-cache lookup with hit/miss](images/img06_dns-steps1-2-resolver_29m15s.jpg)
*[29:15] Whiteboard: "query → recursive resolver", "ISP / Google / Cloudflare", "2) Resolver", "1) local[cache] → IP 192.16...", "Hit" / "Miss".*

**Step 1 — query dispatch:** the user's device (laptop/smartphone) sends a DNS query to a **recursive resolver**. This resolver is typically provided by the user's **ISP** (India-based examples given, per the raw ASR text: "Gio" [likely Jio], "act" [likely Act Fiber], and "AEL" [ASR is unclear here — possibly Airtel, but the audio-to-text mapping is a low-confidence guess]) or by a third-party public DNS provider — the presenter names **Google's public DNS** and **Cloudflare** explicitly.

**Step 2 — local cache check:** once the query reaches the recursive resolver, it first checks its own **local cache** for the corresponding IP.
- **Cache hit:** the resolver "immediately Returns the result" — the IP for `example.com`.
- **Cache miss:** it proceeds to query other resolvers ("other resols").

![DNS step 3: root server, with .com / .co / .in top-level-domain examples](images/img07_dns-step3-root-server_30m41s.jpg)
*[30:41] Whiteboard: "3) Root serve[r]" with example top-level domains ".com", ".co", ".in".*

**Step 3 — root servers:** on a miss, the resolver queries a **root server**. The presenter estimates there are "13 or 14" root servers globally (explicitly uncertain: *"I don't know the exact figure"*), spread worldwide. Root servers don't hold the answer directly but hold **referrals to top-level-domain (TLD) servers** — examples given on the board: `.com`, `.co`, `.in`.

![DNS steps 4–5: TLD server, Authoritative Name Server, output](images/img08_dns-steps4-5-tld-authoritative_31m45s.jpg)
*[31:45] Whiteboard: "4) TLD" server, "Authoritative Name Server" box, "5)" pointing to the "output".*

**Step 4 — TLD server:** the resolver is referred to the appropriate **TLD server** (e.g., the `.com` TLD server for `example.com`), which likewise doesn't have the final IP but returns the address of the **authoritative name server** for `example.com`.

**Step 5 — authoritative name server:** the resolver queries the authoritative name server and finally obtains the actual IP address, which it returns up the chain to the browser/device. The presenter explains the "recursive" name: the resolver "goes deep and deep and deep into different different servers until it finds the IP address."

**Why caching matters for DNS:** because of how much work the full recursive lookup is, DNS "heavily depends on caching" at multiple layers so it "does not have to do all this work for every single request." Layers enumerated, in order of consultation:

![DNS caching layers summary: Local Cache (OS) → Browser Cache → DNS Resolver → ISP / Google / Cloudflare](images/img09_dns-caching-layers-summary_34m20s.jpg)
*[34:20] Whiteboard: layered list — "Local Cache" (OS) → "Browser Cache" → "DNS Cache / Resolver" → "ISP" / "Google" / "Cloudflare".*

1. **Operating system cache** — "most operating systems, it can be Windows or Mac or Linux, maintain some kind of local cach[e] for DNS," checked before going to the recursive resolver.
2. **Browser cache** — "most of the modern web browsers like Chrome, Firefox... maintain their own DNS cache," checked next if the OS cache misses.
3. **Recursive resolver cache** — the resolver itself (ISP-provided or public, e.g., Google/Cloudflare) "also maintain[s] their own cash" so repeat queries can skip the deep chain.
4. **Authoritative name server cache** — the presenter notes "not all of them implemented, but some of them do" also cache, letting further requests skip additional lookups.

---

## 8. Hardware-level caching [35:00 – 38:49]

![Hardware cache-hierarchy diagram: two CPUs each with L1/L2 cache, a shared L3 cache, RAM – Main Memory, and Hard Disk/SSD + Network Card (NIC)](images/img10_hardware-cache-hierarchy_35m10s.jpg)
*[35:10] Whiteboard: pasted "Hardware" reference diagram — CPU × 2 → L1 Cache / L2 Cache (per-CPU) → shared L3 Cache → RAM - Main Memory → Hard Disk/SSD and Network Card (NIC).*

The presenter pivots to hardware caching, noting viewers "from a computer science background" will already know **L1 cache, L2 cache, L3 cache, main memory, hard disk**. On a high level: **CPU chips** do the actual processing; **L1** and **L2** caches sit close to (and are private to) each CPU; **L3 cache** is "a memory unit which is shared between different different caches" (i.e., shared across CPU units); below that sits **RAM (Random Access Memory) / main memory**; and below that, **secondary storage** (hard disk) and network cards.

Purpose: the CPU caches "repeated computations" or frequently/soon-to-be-used data in L1/L2/L3. Worked example: **sequential array access** — for an array like `1 2 3 4 5`, once traversal begins in a direction, "different different Computing units inside your processing units," via "predictive algorithms," pull the whole memory region into a cache (L1/L2), which is why sequential array access is fast.

![Annotated hardware diagram: circling of L3/RAM/disk, an "array" row (1 2 3 4), and "Redis / Memcache" linked to the RAM tier](images/img11_hardware-annotated-redis_37m39s.jpg)
*[37:39] Whiteboard: the same hardware diagram now annotated — a circle around L3 Cache/RAM/Hard Disk/NIC, an arrow to a small row of boxes labeled "1 2 3 4" (the array example), and "Redis / Memcache" circled and linked across to the RAM tier.*

The presenter's focus narrows to **RAM / main memory**: technologies like **Redis** and **Memcached** are called **in-memory key-value store databases** precisely because they store data in RAM. Why RAM is called "random access": unlike a hard disk, where "there is some kind of head which revolves around the dis[k]" — a mechanical, position-dependent process — RAM uses "a bunch of capacitors" and electrical signals to directly address any memory location, so *"it does not matter from what direction you try to access the data, the speed and the time is going to be... almost constant."* That's the origin of the name **Random Access Memory**.

Tradeoff: RAM is fast but (a) limited in capacity ("we don't have random access memory... in abundance") and (b) **volatile** — "whenever you turn off your power, whatever data is stored in random access memory it goes away." This is an explicit tradeoff: "trading off nonvolatility and capacity for speed." Hence RAM cannot replace disk-based secondary storage, which is slower but **persistent** ("does not matter whether your program is accessing it or not... the data persists there because it is physically writing the data in the disk"). In-memory databases like Redis/Memcached use RAM for fast access but rely on secondary storage behind the scenes for persistence, reloading data into RAM on startup.

---

## 9. In-memory key-value NoSQL databases [38:49 – 42:57]

![In-memory key-value NoSQL diagram: "Backend" circled, "Elastic[Cache]", "in-memory" circled, "key-value" circled, "NoSQL database"](images/img12_inmemory-kv-nosql-db_42m38s.jpg)
*[42:38] Whiteboard: "Backend" circled, "Elastic[Cache]" with a box icon, "in-memory" circled, "key-value" circled, "NoSQL database" labels.*

Coming back to backend development context: technologies like **Redis**, **Memcached**, or — for cloud environments — **AWS ElastiCache** are collectively called **"in-memory key-value based NoSQL databases."** The presenter unpacks the name:

- **In-memory:** as compared to traditional databases like **Postgres** or **MySQL** ("not stored in dis[k]"), these are stored in RAM/primary storage — hence fast.
- **Key-value based:** unlike relational databases, which "have very strict schema" requiring tables and rows, these use a simple **key → value** model where the value can be a list, a JSON object, a string, a number, etc. ("different different Technologies offer different different data types" — the presenter says he "won't go deep into that... you can do your own research").
- **NoSQL:** they "don't enforce the strictness of traditional SQL databases," explaining the "NoSQL" part of the name.

---

## 10. Caching strategies: lazy caching and write-through [42:57 – 45:19]

![Caching strategies: "1) Lazy caching (Cache-Aside)" and "2) Write through" with a client/server/DB flow diagram](images/img13_caching-strategies_43m57s.jpg)
*[43:57] Whiteboard: "1) Lazy caching (Cache-Aside)", "2) Write through", with an arrow-heavy flow diagram sketching client → server → DB/cache interaction.*

Two caching strategies, both of which the presenter notes have effectively already been described via the earlier examples:

1. **Lazy caching (a.k.a. cache-aside):** a client requests a resource; the server checks the cache. If present, return it. If not, fetch from the primary storage, **store it in the cache**, then return it to the client — so subsequent requests hit the cache. Named "lazy" because you don't proactively predict and pre-populate the cache from client patterns; you only cache on-demand, "when someone actually requests it."
2. **Write-through caching:** on every mutating request (POST/PUT/PATCH) that creates or changes a resource, the change is written to the database **and**, "at the same time, in the same API call, in the same execution flow," also written to the cache. Tradeoff: write operations carry more overhead (dual writes), but the cache is "always fresh" — "you never serve old data."

---

## 11. Eviction policies [45:19 – 51:13]

![Eviction policies 1–2: "No eviction" and "LRU" with a 4-row example table (keys accessed "Today" vs. "Yesterday")](images/img14_eviction-no-eviction-lru_47m56s.jpg)
*[47:56] Whiteboard: "Eviction", "1) No eviction", "2) LRU =" with an example table — rows 1–3 marked "Today", row 4 marked "Yesterday" — and an incoming key "5".*

Because in-memory caches (RAM-backed, or a capacity-limited managed store like ElastiCache) have limited capacity, at some point the cache fills up and old data must be evicted to make room for new. Four policies are covered:

1. **No eviction:** no eviction policy configured at all — inserting into a full cache simply errors: "you get some error that the memory is full."
2. **LRU (Least Recently Used):** evicts whichever key was accessed longest ago. Worked example: keys **1, 2, 3, 4** in the cache; keys 1–3 were accessed **today**, key **4** was accessed **yesterday**. When a new key **5** arrives and the cache is full, LRU evicts key **4** (the oldest-accessed) to make room for key 5.

![Eviction policies 3–4: "LFU" with a key→frequency table (1:5, 2:10, 3:6, 4:23) and "TTL" introduced](images/img15_eviction-lfu-ttl_49m50s.jpg)
*[49:50] Whiteboard: "3) LFU" table — key 1 → 5 accesses, key 2 → 10, key 3 → 6, key 4 → 23 — with key 1 marked for eviction as key "5" arrives; "4) TTL" introduced below.*

3. **LFU (Least Frequently Used):** tracks access **frequency** rather than recency. Worked example (same four keys, different framing): key **1** accessed **5** times, key **2** accessed **10** times, key **3** accessed **6** times, key **4** accessed **23** times (the presenter calls these "some random numbers"). When key **5** arrives, LFU evicts key **1** — the least frequently accessed — to make room.
4. **TTL-based eviction:** in Redis, a **TTL (time to live)** can be configured per key so a key auto-invalidates after its TTL elapses. As an eviction policy, when a new key needs space, the system evicts whichever existing key has the **lowest remaining TTL** (i.e., closest to expiring anyway).

Practical note: beyond these concepts, actual usage is described as straightforward — pick a compatible client library for your language (example given: **node-redis** for Node.js), then it's just "provide a key, provide a value, store it," and "provide the key" to retrieve it — no SQL-style query complexity or aggregation.

---

## 12. Practical Redis/Memcached use cases in backend engineering [51:13 – 63:53]

### a. Database query caching

![TTL note carried over, plus "1) DB query caching" beginning the use-cases list](images/img16_ttl-db-query-caching_53m57s.jpg)
*[53:57] Whiteboard: residual "4) TTL" note from the eviction discussion, and "1) DB query caching" opening the use-cases enumeration.*

Example: a SQL query with "a lot of joints" (joins) and aggregation, operating over "millions and millions of rows" — compute-intensive — that monitoring shows is hit "pretty frequently" (e.g., from a landing/dashboard page). Fix: cache the query's result with a TTL (example: "for the next 1 hour"). Subsequent requests within the TTL window are served from cache instead of hitting the DB; on modification, the cache entry can be manually updated/deleted.

Real-world example: **e-commerce sites like Amazon** cache **product details, prices, and inventory data** to avoid querying the database on every request. Illustrative scenario: during a MacBook sale, if Amazon didn't cache product details, "millions of users" hitting that page would flood the database with reads for data ("product details for a Macbook") that "does not change very often" — making it "a very good candidate for caching."

Similarly, **social media platforms like Twitter or Facebook cache user profile data**, since profile data changes infrequently ("maybe a couple of times in a year"). Illustrative scenario: a celebrity's profile page might be hit "a thousand times per day," or "a million times a day" around a movie release — a heavily read, rarely written workload, which the presenter identifies as the general signal for reaching for caching: *"whenever we have a read heavy operation and the right [write] is pretty infrequent, we can make use of caching."*

### b. & c. Session storage and API caching

![Session storage and API caching (weather-API example) diagram](images/img17_session-api-caching_58m03s.jpg)
*[58:03] Whiteboard: "2) Session", "3) API" with "weather" circled and converging arrows representing the request flow.*

**Session storage:** referencing "the authentication video in this playlist," after a successful login a **session token** is generated and stored — ideally in **Redis** or another in-memory database — so each subsequent API call's session lookup is fast (RAM access) rather than a slower database read.

**API caching:** example — a backend calling an external **weather API**, doing some computation, and serving its own frontend. Without caching, every frontend request triggers a fresh external API call; at scale this means "thousands of API calls" to the external API, which usually has **rate limits** or **usage-based pricing**. Since weather data "does not change in like seconds or minutes," it's safe to cache — example given: a **TTL of an hour**, after which the cache auto-invalidates and the next request re-fetches and re-caches.

### d. Rate limiting

![Rate-limiting middleware diagram: client → middleware (box) → route/controller, with "X-Forwarded-For" header noted](images/img18_rate-limit-middleware_60m33s.jpg)
*[60:33] Whiteboard: a "middleware" box sitting between the client and the route/controller, annotated `"X-Forwarded-For"`, with a rate value ("50/sec") noted.*

Rate limiting is described as typically implemented via a **middleware** sitting in front of the route/controller. The middleware reads the **`X-Forwarded-For`** HTTP header — "this header is mostly used for implementing rate limiting to find out the... public IP address of your client" — which is "usually added by [a] reverse proxy" (the ASR renders the proxy name as "X"; likely a proxy such as Nginx, not verified from audio). Purpose: default limits like a maximum request count per time window, often to block bot abuse or protect compute-intensive endpoints.

![Worked rate-limit example: IP "10.12.1.9", incrementing counter "1+2+3+4...", "429", "Too many...", storage in Redis](images/img19_rate-limit-counter-example_61m55s.jpg)
*[61:55] Whiteboard: the worked example — rate limit `"50/[per] min"` (the presenter's spoken example alternates between "per second" and "per minute"), header `"X-Forwarded-For"`, IP `"10.12.1.9"`, counter incrementing `1+2+3+4...`, response `"429"`, `"Too many [requests]"`.*

Worked example: assume a limit of **50 requests per minute** per client (the presenter states the example both as "50 requests per second" and, moments later, explicitly as "1 minute... let's say 1 minute" — treat the exact unit as illustrative rather than fixed). On each request, the middleware extracts the client IP from `X-Forwarded-For` (example IP: **10.12.1.9** — read approximately from the whiteboard digits), looks up a counter for that IP for the current window, and increments it (1 → 2 → 3 → 4...). If the counter exceeds the configured limit (50) within the window, the middleware blocks the request and returns HTTP status **429**, meaning **"Too Many Requests."**

Why this counter is stored in **Redis** (an in-memory database) rather than a relational database like Postgres/MySQL: it is technically possible to use a relational DB (it has persistent storage), but reading/writing there is slower — the presenter estimates a difference of "20 or 30 milliseconds" — which matters for per-request latency at scale. Additionally, storing a counter that's updated on every request in a relational DB would flood it: illustrative scale example — "a th[ousand] users" each making "100 request[s] per minute" would overload the database with pure rate-limiting traffic. Two reasons given for using Redis here: (1) minimizing added API latency, and (2) avoiding unnecessary database load.

---

## 13. Wrap-up [63:53 – 64:22]

The presenter summarizes the ground covered: what caching is, why it's used, real-world examples, why in-memory caches are called "in-memory" (RAM vs. primary storage speed), and Redis's core components and use cases. Closing pointer: try **Redis**, or its open-source alternative **Valkey** (ASR: "V key"), by installing a language-appropriate client library and comparing data access against a relational database hands-on.

---

## Key Takeaways

- **Caching = keeping a fast-access subset of primary data**, chosen by usage frequency/recency/predicted future use, to cut the time and effort of retrieving or computing something.
- **Two universal triggers for reaching for caching:** avoiding repeated heavy computation, and avoiding re-sending/re-fetching large volumes of data (illustrated via Google search, Netflix CDN, and X/Twitter trending topics).
- **Three levels of caching relevant to backend engineers:** network (CDN, DNS), hardware (L1/L2/L3, RAM), and software (libraries/clients around in-memory stores like Redis).
- **CDN mechanics:** DNS routes a request to the nearest PoP (a cluster of edge servers); edge cache hit serves directly, a miss fetches from the origin server and caches the result, with a TTL controlling freshness.
- **DNS caching is layered:** OS cache → browser cache → recursive resolver cache (ISP or public providers like Google/Cloudflare) → (sometimes) authoritative name server cache — each layer short-circuits the expensive recursive lookup through root servers → TLD servers → authoritative name server.
- **Hardware caching (L1/L2/L3/RAM)** trades capacity and persistence for speed; RAM's "random access" name comes from constant-time addressing via electrical signals versus a disk's mechanical, position-dependent access.
- **In-memory key-value NoSQL databases** (Redis, Memcached, AWS ElastiCache) are fast because they live in RAM, and flexible because they use a simple key→value model instead of a strict relational schema.
- **Two caching strategies:** lazy/cache-aside (populate cache on miss) and write-through (write DB and cache together, at the cost of write overhead, for guaranteed freshness).
- **Four eviction policies:** no eviction (errors when full), LRU (evict least-recently-accessed), LFU (evict least-frequently-accessed), TTL-based (evict soonest-to-expire).
- **Four concrete backend use cases for Redis/Memcached:** database query result caching (e.g., Amazon product data), session/token storage, external API response caching (e.g., weather data), and rate-limiting counters keyed by client IP (via `X-Forwarded-For`), returning HTTP 429 when a limit is exceeded.

---

*Method: transcript and chapters via yt-dlp (no chapters published on this video, so section breaks follow the talk's own numbered lists and topic shifts); video downloaded locally at 1080p60 (format 299) and frames extracted at exact timestamps with PyAV; no presenter-occlusion compositing was needed since the presenter's webcam is a small, fixed, non-overlapping circle in the top-right corner throughout.*
