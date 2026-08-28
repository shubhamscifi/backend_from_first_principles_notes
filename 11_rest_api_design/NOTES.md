# 11. Complete REST API Design

[Watch on YouTube](https://www.youtube.com/watch?v=RG6q57DwV8Y) — **Sriniously** · 123:34 (7414s) · uploaded 2025‑02‑08 · 85,396 views (at capture time)

Video 11 of the *Backend from First Principles* playlist. From the description: "In this video we cover API design end to end." The channel's Discord is at `discord.gg/NXuybNcvVH`; the presenter also runs a side project on tech history at `fascinatingtechhistory.xyz`. The whole video is a single continuous screen-recording with a small webcam picture-in-picture in the top-right corner: the first ~58 minutes are drawn live on an **Excalidraw** whiteboard (dark canvas, hand-drawn diagrams), and the remaining ~65 minutes are a live demo inside **Insomnia** (described in-video as "an alternative to Postman... [with] lesser features and... lighter in weight"), building out a real, running local API (`http://localhost:3000`).

**Note on assumptions**: the video has no author-provided chapters; the section boundaries and titles below are inferred from topic shifts in the transcript and confirmed against the whiteboard/screen content. No versioning (`/v1`) is used in the live demo URLs even though the video recommends it, because the presenter explicitly skips it "since it is just a demo."

---

## 1. Introduction — Why API Design Standards Matter [0:00 – 4:37]

![Title card](images/01_title.jpg)
*[0:09] — Excalidraw canvas reading "API Design" — the video's opening slide.*

The presenter frames this as one of the most important videos in the playlist. Key points:

- The video focuses **only on REST APIs**, not on other API technologies: "we have RPC calls and we have graphql etc etc so in this one we are going to only focus on rest API one of the most used API standards."
- Even experienced backend engineers still get confused by basic questions: should a URI path segment be plural or singular; when updating a resource, should you call PATCH or PUT; if an operation isn't a plain CRUD action, which HTTP method applies; and which HTTP status code fits which scenario.
- Reason for the confusion: REST conventions were established when "the state of the internet and the state of the web and the state of the clients and the state of the servers were very different from what we have today." Back then, **MPAs (multi-page applications)** dominated; today, **SPAs (single-page applications)** are the norm, where the first request downloads all the JavaScript and the client handles routing itself.
- The video's goal is explicitly **not** to invent new standards but to extract a consistent set of rules/guidelines from the existing REST standard, so teams can "focus on our business logic instead of worrying about whether our API is restful or not."
- Planned scope for the video: designing resources, designing routes, success responses, error responses, status codes, what data to accept, and more — "everything related to API design."

---

## 2. A Brief History of the Web and REST [4:37 – 15:00]

![Tim Berners-Lee's six 1990 inventions](images/02_tbl_inventions.jpg)
*[6:35] — Whiteboard: "Tim Berners-Lee" / "1990" with a numbered list of his six inventions: 1) URI, 2) HTTP, 3) HTML, 4) (first) Web server, 5) (first) Web browser, 6) WYSIWYG (editor).*

- In **1990**, **Tim Berners-Lee** started a project called the **World Wide Web** "to share knowledge with the whole world" — described as the initial motivation for what we call the Internet today.
- Within about a year he invented: (1) **URI** — Uniform Resource Identifier; (2) **HTTP** — the protocol used to communicate between client and server (covered in an earlier video in the playlist); (3) **HTML** — the markup language, "the skeleton of a page"; (4) the first web server; (5) the first web browser; (6) the first WYSIWYG ("what you see is what you get") HTML editor, built directly into the browser.
- All of these are still in use today in more advanced forms — HTTP started at 1.1 and has since gone through 2.0 and 3.0.
- **The problem**: the World Wide Web headed toward breakdown from exponential user growth that Berners-Lee "had not accounted for... when he was building the project."

![Roy Fielding's REST constraints 1–4](images/03_fielding_constraints_1to4.jpg)
*[10:55] — Whiteboard: a photo of Roy Fielding labeled "Roy Fielding (2000) / Architecture for the web," with constraints 1) Client‑server, 2) Uniform interface, 3) Layered system, 4) Cache being written out.*

- Around **1993**, **Roy Fielding**, "the co-founder of the Apache HTTP server project," became concerned about this web scalability problem and proposed a set of constraints. The six constraints, as given in the video:
  1. **Client–server** — separation of concerns: the client handles UI/UX, the server handles data storage and business logic (front end vs. back end); lets each evolve independently and improves scalability.
  2. **Uniform interface** — a standardized way for different web components to communicate; itself has **four sub-constraints**: *resource identification*, *resource manipulation through representation*, *self-descriptive messages*, and *hypermedia as the engine of application state (HATEOAS)*.
  3. **Layered system** — the architecture is composed of hierarchical layers, and each layer can only see/interact with the layer immediately below it; enables adding intermediate components like **load balancers** and **proxy servers** without affecting core functionality.
  4. **Cache** — server responses must be explicitly labeled cacheable or non-cacheable, so clients can cache and reduce server load, improve network efficiency, and get faster response times.
  5. **Stateless** — each client request must carry all the information the server needs to process it; the server does not remember prior requests or store client context between requests. This improves reliability, scalability, and lets *any* server in a load-balanced pool (e.g. round-robin) handle any request.
  6. **Code on demand** *(optional)* — servers can temporarily extend client functionality by sending executable code (e.g. JavaScript) to the client. Explicitly called out as optional and not heavily used in practice.

![Constraints 4–6 plus HTTP 1.1 / REST (2000)](images/04_fielding_constraints_5to6.jpg)
*[14:14] — Same whiteboard scrolled down: constraints 4) Cache, 5) Stateless, 6) Code on demand, with "HTTP 1.1" and "2000 REST" added below.*

- Fielding later worked with Berners-Lee to increase the web's scalability and standardize their designs; together "they wrote a specification for the new version of HTTP which we today know as **HTTP 1.1**" — the first standard version of the protocol.
- In the year **2000**, after the web's scalability crisis had eased, Fielding named and described the web's architecture style in his **PhD dissertation**, calling it **REST — Representational State Transfer**.

![Roy Fielding's dissertation](images/05_fielding_dissertation.jpg)
*[14:29] — Screen share of the actual dissertation PDF, hosted at `ics.uci.edu/~fielding/pubs/dissertation/fielding_dissertation.pdf`, open to the Table of Contents (Chapter 1: Software Architecture; Chapter 2: Network-based Application Architectures; etc.).*

- The presenter recommends searching "Roy Fielding rest paper" to find this original document directly, calling it "a must read if you are a backend engineer" for the context on where these patterns and standards originated.

---

## 3. Why "REST"? Representational State Transfer, Explained [15:00 – 21:53]

- Breaking the name **REST (Representational State Transfer)** into its three parts:

  1. **Representational** — resources (data/objects) are represented in a specific format depending on the server and client involved. Formats mentioned: **JSON** ("the most popular... representation format that we have these days"), **XML**, and **HTML**. Example: server-to-server communication tends to use JSON, while server-to-browser communication tends to use HTML. The same resource (e.g. a "user" resource with `id`, `name`, `createdAt` fields) can be represented differently for different clients — JSON for an API client, HTML for a web browser.

  2. **State** — "the current condition or attributes of a particular resource." Each resource has a state that is transferred between client and server, driven by its representation.

     ![Amazon shopping-cart "state" example](images/06_amazon_cart_state.jpg)
     *[20:04] — Whiteboard: "2) State" next to a circled "Amazon" example, and "3) Transfer" with a client/server + HTTP GET sketch below.*

     Worked example: an Amazon shopping cart's **state** includes all its items, their quantities, and the total price — this is "a state of a particular resource... that is transferred between a client and a server with each API call."

  3. **Transfer** — "the movement of resource representations between client and server." Since it's a client-server model, data moves via a common standard (**HTTP**) using its methods: **GET, POST, PUT, DELETE, PATCH, OPTIONS, HEAD**. Example given: fetching a web page via a GET request transfers a representation from server to client.

     ![REST tree diagram (Format / State)](images/07_rest_tree_diagram.jpg)
     *[20:46] — Whiteboard: a small tree headed "REST" branching into numbered items "1) Format" and "2) State" (drawn progressively; a client/server/HTTP GET sketch sits above it).*

- Putting the three together: REST "describes an architectural style where... resources are representated in different formats... the state of these resources can be transferred between server and client... [and] clients and servers communicate... by sharing these representations of a resource," with the whole system following the specific scalability constraints discussed above.
- Explicitly framed as background theory: "this is all the theory that you need to understand on a very high level, you don't need to remember any of it, but this gives you a little bit of context."

---

## 4. URL Anatomy and API Route Conventions [21:53 – 31:00]

![Generic URL structure](images/08_url_structure.jpg)
*[22:58] — Whiteboard: a fully color-coded generic URL, `https://sriniously.xyz/blog/zist?q=something#header` — scheme in green, domain in blue, path in orange, query string in magenta, fragment in white.*

- **Anatomy of a typical website URL**:
  - **Scheme** — `http` or the encrypted `https`.
  - **Authority / domain** — may include a subdomain; the example uses the presenter's own domain `sriniously.xyz`.
  - **Resource / path** — what is being accessed; the `/` character represents a **hierarchical relationship** between resources.
  - **Query parameters** — key/value pairs, typically used with GET APIs to pass filters or extra information to the server.
  - **Fragment** — navigates the browser to a specific section of a page when first loading it (e.g. `#header`).

![API URL with subdomain, version, and plural resource](images/09_api_url_plural.jpg)
*[25:56] — Whiteboard: `https://api.example.com/v1/books`, annotated with "Goodreads" as the example platform.*

- **Typical API URL structure** (industry convention, not a hard rule): scheme `https`; a **subdomain** of `api` (e.g. `api.example.com`); a **version** segment (e.g. `/v1` or `/v2`); then the resource path.
- Worked example: a **Goodreads**-like platform ("a platform where there are a lot of books, there are a lot of authors, and books are associated with authors; you can provide your reviews, feedback etc.").
- **Rule #1 — always plural.** Whatever resource a route serves must always be named in the **plural** form in the path segment. So the "list all books" endpoint is `api.example.com/v1/books`, not `.../book`.

![Book vs. books — the singular mistake](images/10_book_vs_books.jpg)
*[27:46] — Whiteboard: the plural "/books" route with a green underline annotation confirming the correct plural form.*

- Common mistake called out explicitly: when fetching a *single* book, people often write the path as singular (`/book/{id}`). This is wrong — even a single-resource route must keep the collection name **plural** (`/books/{id}`), because the route is still conceptually addressing one entry from the `books` collection.
- **Readability rule**: never put spaces or underscores in a URL (path segment, slug, or ID). "You should not put spaces or underscores in a URL."

![Harry Potter slug conversion](images/11_harry_potter_slug.jpg)
*[30:10] — Whiteboard: full slug-conversion diagram — "Harry Potter" → lowercase "harry potter" → hyphenated "harry-potter" → final route "/books/harry-potter."*

- **Slug** — "a human readable representation of some property of that resource which is ideal to put inside a URL." Conversion recipe demonstrated with the book title "Harry Potter":
  1. Lowercase everything (avoids case-mismatch problems across different server/client/OS environments the URL will travel through).
  2. Replace every space with a hyphen.
  3. Result: `harry-potter`, giving the final route `/books/harry-potter`.
- **Hierarchical relationship of `/`**: the forward-slash in a path segment always signals a parent→child relationship between resources — e.g. `books` is the first level of hierarchy (the collection), and the specific book identifier/slug beneath it is the second level (one member of that collection).

---

## 5. Idempotency and HTTP Methods [31:00 – 46:26]

- **Idempotency, defined**: "the property of certain operations in which performing the same action multiple times has the same effect as performing it once." In REST API terms: no matter how many times the client repeats a particular request, the resulting server-side outcome stays the same — "even if I call an API once or I call the API a thousand times, the outcome... should be the same."
- Five major HTTP methods used for data operations: **GET, POST, PUT, PATCH, DELETE**. Two more exist but are used less centrally: **HEAD** (fetches header information) and **OPTIONS** (used in a CORS flow to check whether an origin is allowed).

![The five HTTP methods](images/12_http_methods_list.jpg)
*[34:01] — Whiteboard: "GET POST PUT PATCH DELETE" written out as the five core methods.*

- **GET — idempotent.** Retrieves data; performing it repeatedly never changes server state, so the outcome is always the same **for that call itself**. (The video notes a subtlety: if a *different* client creates a new resource in between two GET calls, the response can differ — but that's not counted against idempotency, because idempotency is about "what side effect can you cause in the server," not about the raw response payload possibly reflecting someone else's changes.)

![PUT/PATCH idempotency diagram](images/13_put_patch_idempotency.jpg)
*[38:42] — Whiteboard: circles for "GET POST PUT PATCH DELETE," with a "b" (value B) and a "User" circle containing "name" pointing at "a," illustrating the A→B→B update example.*

- **PATCH vs. PUT — both idempotent, but semantically different**:
  - **PATCH** — updates *part* of a resource (e.g. one or two fields). Used when only a subset of fields needs to change.
  - **PUT** — completely *replaces* the resource's representation using the client's payload; every field (including unchanged ones) must be resent, or the server will overwrite the record with only what was sent.
  - Worked example: a user object has `id`, `name`, `createdAt`. To rename the user with PATCH, the client sends only `{ name: <new value> }`. With PUT, the client must resend the full object (`id`, `name`, `createdAt`, etc.) so the server can fully replace the stored instance.
  - The presenter's personal practice: "I have personally not used a PUT implementation of an update API as much" — PATCH is preferred because in modern JSON/SPA-heavy APIs you typically only send changed fields; PUT was more of an MPA-era pattern. PUT and PATCH are often used interchangeably in practice, which the video says is "fine to some extent" for internal APIs, but a **public** API should stick to the correct semantic method so integrators aren't given a wrong assumption about your API's behavior.
  - Idempotency proof: if a user's name starts as **A**, the first call changes it to **B** (the side effect). A second identical call sends the same payload (still B→B) — no new side effect occurs, "it does not matter how many times you call that API... the result will be same after each operation."

![DELETE idempotency diagram](images/14_delete_idempotency.jpg)
*[40:39] — Whiteboard: "DELETE" circled, with call markers "1" and "2" illustrating the first (successful) and second (404) delete calls.*

- **DELETE — idempotent.** Example: deleting user `id=1`. First call: the user is deleted (the side effect). Second, identical call: the server checks and finds the user no longer exists, so it returns a **404** error ("resource not found") — but this causes **no further side effect**. "You can call it a million times, you'll get the same error a million times... you only made the change in the first API call."

![POST non-idempotent diagram](images/15_post_nonidempotent.jpg)
*[43:19] — Whiteboard: "POST" circled twice, with a payload sketch containing "name / desc / wt / dt" (name, description, weight, dimensions) representing the book-creation body.*

- **POST — the only non-idempotent method** among the core five. Used to create a new resource. Worked example: creating a new **book** via POST with `name`, `description`, `weight`, `dimensions` in the body. Calling the exact same POST a second time creates a **second, distinct book** with a new ID (generated at the database level — UUID or serial `1, 2, 3, 4...`), even with identical field values, because "IDs are usually generated at the database level... that's the reason you can have multiple books with the same kind of properties... but the IDs will be different." Calling the API 1,000 times creates 1,000 new books — the side effect changes with every call, which is exactly why POST is non-idempotent. (Aside: if a schema enforces a *unique* name constraint, a repeat POST could instead fail with a duplicate-name error — but the video's working assumption is that names are *not* unique, only IDs are.)

![Custom action via POST: send-email example](images/16_custom_action_sendemail.jpg)
*[46:04] — Whiteboard: "POST /send-email," with "Custom" circled, and "target: @..." as the payload field.*

- **Non-CRUD ("custom") actions use POST.** Because the REST spec doesn't define a method for arbitrary custom operations, "the REST API spec has made the POST method open-ended" — whenever an action doesn't fit fetch/create/update/delete, POST is the fallback. Worked example: a `send-email` action/API, whose payload is `{ target: <email address> }`; the server extracts the target email and sends it. This is "not a fetch operation," and "not a create operation, [not] update or delete either" — hence a **custom action**, implemented with POST.

---

## 6. From Requirements to Resources — the Design Workflow [46:26 – 57:59]

- Restating **why** to follow standards: without them, an API's error/success behavior, payload shapes, and correct methods are only discoverable by reading the source code (if accessible) or by trial-and-error — "a lot of room for error... a lot of room for confusions and assumption." Following a common standard means consumers "do not have to do any kind of guess work," which the video estimates cuts integration effort a lot, "assuming that... the standards are at least 80% followed in most cases" — resulting in fewer bugs, fewer confusions, and fewer sync calls with integrators.

![RESTful workflow diagram](images/17_workflow_diagram.jpg)
*[53:28] — Whiteboard: User icon → "Frontend" → "API" → "DB," labeled "Resources," with "Proj mgmt SAAS" written below as the running example.*

- **First step as a backend engineer, before writing any code**: start from the **UI/wireframe design** (Figma or similar), because it shows how the *end user* — not the frontend engineer — will actually interact with the platform's data. Chain of consumption: Users → Frontend (built by the frontend engineer) → API (built by you, the backend engineer) → Database.
- **Resources = nouns.** "The resources are basically any kind of nouns that you can identify from your wireframes or by talking to your clients... whatever noun you can find [in the requirements] — those are your resources." Framed explicitly as an oversimplified but effective thumb rule.
- **Worked example** — a project-management SaaS platform, "something like Jira or Linear." Walking through the wireframes/requirements surfaces these nouns/resources, in the order given: **projects**, **users**, **organizations** (users can belong to different organizations), **tasks** (each project has tasks), and **tags** (tasks can be organized with different tags).
- After resources are identified, the next step is normally the **database schema** design — explicitly deferred to "the next video" in the playlist, since this video is only about the REST API layer. A very quick schema is sketched here just to continue into the API design phase.

![Database schema — Organization / Project / Task](images/18_db_schema.jpg)
*[56:12] — Screen share of a TypeScript-style interface definition for the three demo tables, in full:*
```
Organization {
  id: string;
  name: string;
  status: "active" | "archived";
  description?: string;
  createdAt: string;
  updatedAt: string;
}
Project {
  id: string;
  name: string;
  organizationId: string;
  status: "planned" | "in-progress" | "completed";
  description?: string;
  createdAt: string;
  updatedAt: string;
}
Task {
  title: string;
  projectId: string;
  status: "pending" | "in-progress" | "completed";
  priority: "low" | "medium" | "high";
  assignedTo?: string;
  assignedAt?: string;
  description?: string;
  createdAt: string;
  updatedAt: string;
}
```

- With the schema in place, the next step is figuring out "what are the actions that a client... needs to perform on our server" — typically starting from a **CRUD template** per resource: fetch-all, get-a-single-resource, update, delete, create (the video calls this out loud as "CR[UD] operations — create, read, update, and delete"). Only after the actions are known do you move into the **API interface design** itself — which is what the rest of the video demonstrates, using **Insomnia** ("an alternative to Postman... lesser features... lighter in weight") rather than jumping straight to code: "we are designing the interface point, not the execution point."
- Three resources are carried into the demo: **organization**, **project**, and **task** (only organization and project are actually built out on screen; task is named but not demoed).

---

## 7. Live Demo, Part 1 — the Organization Resource [57:59 – 99:14]

All requests target `http://localhost:3000` (no `/v1` version prefix, since this is "just a demo"). Five endpoint types are planned for Organization up front: create, get-all, get-single, update, delete.

### List and create

- **List Organizations** — `GET /organizations` → on the very first call, an empty response (no organizations exist yet).

![Create Organization — 201 Created](images/19_create_org_201.jpg)
*[64:03] — Insomnia: `POST http://localhost:3000/organizations`, body `{"name":"org1","status":"active","description":"soome descr"}` → **201 Created**, 24 ms, 117 B: `{"id":"qd3s2e4j7","createdAt":"2025-02-08T12:15:41.513Z","name":"org1","status":"active","description":"soome descr"}`.*

- **Create Organization** — `POST /organizations`. Server-managed fields (`id`, `createdAt`, `updatedAt`) are excluded from the client payload; only `name`, `status`, `description` are accepted. Response code convention: **201 Created** is returned "when a new resource is created," and the newly created entity is echoed back as-is.
- List/Create share the **same URL**; the server differentiates them purely by **HTTP method** — POST routes to the create controller, GET routes to the list controller.

![List Organizations — 200 OK with pagination envelope](images/20_list_org_200.jpg)
*[65:13] — `GET http://localhost:3000/organizations` → **200 OK**, 14 ms, 162 B: `{"data":[{"id":"qd3s2e4j7", ...}],"total":1,"page":1,"totalPages":1}`.*

- Calling List again now returns the one created organization, with status **200** ("we return 200 status code when it is a successful response; 201 is when we create something, but 200 is when it is just a success response").

### Pagination

- **Why paginate**: serializing/deserializing very large lists (the video's example: "a thousand organizations") is a heavy operation that introduces latency, and users generally only view "10 or 20" records at once anyway (scrolling or paging through more). Pagination returns only a portion of the data per call.
- **Response envelope fields**: `data` (the returned slice), `total` (total count of all matching resources in the DB, independent of the page size), `page` (which page this response represents), `totalPages` (total number of pages available) — useful for the client to show "you have around 50 organizations, you're viewing 10" and to know when to stop requesting more pages (e.g. for infinite scroll, stop once `page === totalPages`).
- **Query parameters**: `limit` (how many items per response) and `page` (which slice). **Sane defaults**: if the client omits them, the server should default `page=1` and `limit` to something like 10 or 20 — never throw a validation error for missing pagination params.
- Four more organizations are created (`org2`–`org5`) so five exist in total, to demonstrate pagination.

![Pagination — limit=2&page=1](images/21_pagination_limit2.jpg)
*[73:35] — `GET /organizations?limit=2&page=1` → **200 OK**, 16 ms, 280 B: `data` = [org5 (`2yrvxs4hn`), org4 (`l0eyiz7hh`)], `total: 5`, `page: 1`, `totalPages: 3`.*

- With `limit=2` over 5 total organizations, there are 3 pages (2 + 2 + 1 entries). Page 1 returns the two **latest** organizations first (org5, org4) — confirming the default sort is by creation time, descending. The video walks through `page=2` (returns org3, org2) and `page=3` (returns org1 alone) verbally, matching this 2/2/1 split (not separately screenshotted here, since the mechanism is identical to page 1).

### Sorting

![Sort ascending by name](images/22_sort_ascending.jpg)
*[80:58] — `GET /organizations?sortBy=name&sortOrder=asc` → **200 OK**, 15 ms, 634 B — data returned in ascending name order: org1, org2, org3, org4...*

- A list API should also support **sorting** via two query parameters: `sortBy` (which field, e.g. `name`) and `sortOrder` (`asc`/`desc`).
- **Sane default**: even if the client passes no sort parameters at all, the server must still apply a deterministic default — otherwise "you have to explicitly do sorts... [or] you'll get the response in a random order because the database does not store entries in any kind of sequence." The video's default: sort by `createdAt`, **descending** ("we want to list all the entities... in the descending order of their creation... that is a natural thing to assume from the server side"). When the client explicitly requests `sortOrder=asc` (as shown), that overrides the default and returns org1 through org5 in ascending name order.

### Filtering

![Filter status=archived](images/23_filter_archived.jpg)
*[82:47] — `GET /organizations?status=archived` → **200 OK**, 16 ms, 164 B: `data` = [{"id":"gepf8rbnh","createdAt":"2025-02-08T12:55:46.737Z","name":"org6","status":"archived","description":"soome descr"}], `total: 1`, `page: 1`, `totalPages: 1`.*

- **Filtering** — the client can add query parameters matching resource fields to narrow a list. Demonstrated with an org6, created with `status: "archived"`. `?status=archived` returns only org6; `?status=active` (also demonstrated, not screenshotted separately) returns only the active ones. A second filter field is also demonstrated conceptually — filtering by `name` — returning just the one organization whose name matches.

### Update, get-single, delete, and 404 semantics

![Update Organization — PATCH](images/24_patch_update_org.jpg)
*[86:36] — `PATCH http://localhost:3000/organizations/gepf8rbnh`, body `{"status":"active"}` → **200 OK**, 10 ms, 156 B: full updated entity, now including `"updatedAt":"2025-02-08T13:04:07.567Z"`.*

- **Update (PATCH) Organization** — demonstrated by flipping org6's status from `archived` back to `active`, sending only the changed field. Returns **200** (not 201, since nothing new was created) plus the full updated entity, including a new `updatedAt` timestamp.

![Get single Organization — 200](images/25_get_single_org.jpg)
*[88:24] — `GET http://localhost:3000/organizations/gepf8rbnh` → **200 OK**, returning the full org6 entity (status now "active").*

- **Get single Organization**, **Update**, and **Delete** all share the same route shape: server address + plural resource name + `/` + the resource's dynamic ID parameter — "the only thing that will differentiate them is the method."

![Delete Organization — 204 No Content](images/26_delete_org_204.jpg)
*[89:14] — `DELETE http://localhost:3000/organizations/gepf8rbnh` → **204 No Content**, 6 ms, 0 B — "No body returned for response."*

- **Delete Organization** returns **204 No Content** with an empty body — the operation succeeded but there's nothing to send back.

![Get after delete — 404](images/27_get_org_404.jpg)
*[91:47] — `GET http://localhost:3000/organizations/gepf8rbnh` (now deleted) → **404 Not Found**, 10 ms, 34 B: `{"error":"Organization not found"}`.*

- Fetching the now-deleted organization returns **404 Not Found** — "you are requesting a particular resource which has [this] ID and that resource does not exist in the server."

![Empty filter result — still 200, never 404](images/28_empty_filter_200.jpg)
*[93:08] — `GET /organizations?status=random` → **200 OK**, 16 ms, 45 B: `{"data":[],"total":0,"page":1,"totalPages":0}`.*

- **Key rule** explicitly called out: a **list** endpoint that matches zero records must still return **200 OK** with an empty array — never 404. "If it's a list API call and there is no data, you should return an empty array with 200 response instead of returning 404. 404 is only returned when the client is requesting for a particular entity which does not exist in the server," not when a filtered *list* simply comes back empty.

### Custom action — Archive

![Archive Organization — custom POST action](images/29_archive_custom_action.jpg)
*[98:15] — `POST http://localhost:3000/organizations/2yrvxs4hn/archive` → **200 OK**, 10 ms, 158 B: org5, `status` now `"archived"`, plus a fresh `updatedAt`.*

- Archiving an organization is **not** modeled as a plain PATCH on the `status` field, even though the end effect looks like a status update. Reasoning given: archiving an organization is likely to cascade into other server-side operations that are opaque to the client — e.g. all the projects under that organization might also need to be removed/deleted, involved users might need to be notified/emailed, and all tasks under those projects might need to be deleted too. Because of this hidden business logic, it's treated as a **custom action**, built with **POST**, following the hierarchical route pattern: server address → resource collection (plural) → specific resource ID → action name → `/organizations/{id}/archive`.
- Important status-code lesson drawn from this: "you should not blindly assume that every POST call will have the response code of 201" — this custom action returns **200**, since it didn't create a new resource (compare with Clone Project below, which *does* create something and correctly returns 201).

---

## 8. Live Demo, Part 2 — the Project Resource [99:14 – 116:33]

The same design pattern is repeated for **Project**, "so that you can internalize all the patterns... it does not matter how many resources do you have, the patterns still remain the same." Insomnia requests are organized into "org" and "project" folders for clarity.

![Create Project — 201 Created](images/30_create_project_201.jpg)
*[103:06] — `POST http://localhost:3000/projects`, body `{"name":"project1","organizationId":"1","status":"planned","description":"some random value"}` → **201 Created**, 9 ms, 149 B: `{"id":"220h9ve4h","createdAt":"2025-02-08T13:27:58.160Z","name":"project1","organizationId":"1","status":"planned","description":"some random value"}`.*

- **Create Project** follows the identical shape: server-managed fields excluded; `name`, `organizationId`, `status`, `description` accepted from the client.
- **Cross-resource consistency principle** (explicitly stated as one of the most important traits of a good backend engineer): "you should always try to be consistent when it comes to the JSON payloads... you should not try to rename fields when the context is the same." If Organization's payload uses the key `description`, Project's payload must use the same key `description` — not, e.g., `desc` — because a frontend engineer who already integrated one endpoint will assume the same field names apply elsewhere; breaking that assumption "wastes their time" and causes avoidable validation errors. The same consistency applies to route conventions — since `organizations` is plural, `projects` must also be plural, not `project`.
- All JSON keys, whether in payloads or responses, should follow **camelCase** — "that is a common standard when it comes to JSON."

![Project pagination — limit=1&page=2](images/31_project_pagination.jpg)
*[104:49] — `GET /projects?limit=1&page=2` → **200 OK**, 11 ms, 194 B: `data` = [{"id":"m43x2q5gv","createdAt":"2025-02-08T13:29:47.245Z","name":"project2","organizationId":"1","status":"planned","description":"some random value"}], `total: 3`, `page: 2`, `totalPages: 3`.*

- Two more projects are created (project2, project3) to demonstrate pagination the same way as before; sorting and filtering are noted as working identically to the Organization endpoints and are not re-demonstrated separately.

![Update Project — PATCH](images/32_patch_project.jpg)
*[111:29] — `PATCH http://localhost:3000/projects/g0l8e774b`, body `{"description":"new description"}` → **200 OK**, 6 ms, 186 B: full updated entity (`name: "project3"`), now with `"updatedAt":"2025-02-08T13:37:59.400Z"` and `"description":"new description"`.*

- **Update (PATCH) Project** — again, only the changed field is sent in the payload.

![Delete Project — 204 No Content](images/33_delete_project_204.jpg)
*[112:10] — `DELETE http://localhost:3000/projects/g0l8e774b` → **204 No Content**, 5 ms, 0 B.*

- **Get Project** and **Delete Project** again follow the same GET/PATCH/DELETE route-sharing pattern already established for Organization.

![Clone Project — custom POST action, 201 Created](images/34_clone_project_201.jpg)
*[115:36] — `POST http://localhost:3000/projects/m43x2q5gv/clone` → **201 Created**, 10 ms, 157 B: `{"id":"r7gxyetq3","createdAt":"2025-02-08T13:42:38.791Z","name":"project2 (Clone)","organizationId":"1","status":"planned","description":"some random value"}`.*

- **Custom action — Clone Project**: the requirement is that the frontend can "clone" a project, duplicating all its values under a new ID. The video explains why this is *not* simulated by simply calling Create Project with copied field values: cloning might also need to cascade-copy the project's tasks, or email the project owner that a clone happened — server-side behavior the client can't know or control. So it's built as an explicit custom action, `POST /projects/{id}/clone`, with no payload in this demo (though the video notes a real implementation might accept override fields). Unlike the Archive action, this one **does** create a brand-new resource server-side, so it correctly returns **201 Created** rather than 200 — reinforcing the point that a custom POST's status code depends on what actually happens on the server, not on any fixed rule tied to the HTTP method.

---

## 9. Best Practices and Closing Advice [116:33 – 123:34]

![Closing checklist](images/35_final_recap.jpg)
*[121:12] — Whiteboard, in red: "1. Interactive documentaktion" / "2. Make it intuitive and consistent" / "3. Provide sane defaults" / "4. Avoid abbreviationsk" (handwritten, with minor spelling slips in the original).*

Four closing recommendations, as given:

1. **Provide interactive documentation.** Integrate a tool like **Swagger/OpenAPI** from the initial planning stage, so it doubles as both a live testing playground and documentation for integrators. The video frames this as a mark of seniority: "one of the most important things that sets [you] apart as a backend engineer [is] how consistently and how frequently you... create, maintain, and update your OpenAPI or Swagger documentation."
2. **Make your API intuitive and consistent.** Every route, dynamic parameter, custom action, and JSON payload should follow a single pattern throughout the API. Even if you can't follow the *global* REST standard for some reason, "follow something... and stick to it" — never change styling or patterns across different resources or endpoints, since that's "a huge pain point" for integrators.
3. **Provide sane defaults.** Applies to pagination (default `page`, default `limit`, default `sortBy`/`sortOrder` as covered above) and to POST payloads generally — "only require the amount of information that you absolutely need to create that entity," and default the rest sensibly. Example given: if a client creates an Organization without specifying `status`, the server should default it to `"active"`, since that's the sensible business default.
4. **Avoid abbreviations** — e.g. never shorten `description` to `desc`. The reasoning: "the amount of information you have while creating APIs... is not the same amount of information that the people will have who are integrating your APIs," so keep field/parameter names full and self-explanatory.

**Closing message**: a REST API "is designed in the initial form; it is not coded or programmed right away" — the recommendation is to always start API work with an interface-design session in a tool like Swagger, Insomnia, or Postman, entirely before writing implementation code in any given language ("whether it is Go, whether it is Node, or any other language"). Designing the interface first surfaces insight into how consumers will actually use the API and pushes toward more intuitive design decisions. The video notes it deliberately never discussed any programming language or framework — the entire 2+ hours are scoped strictly to interface design.

---

## Key Takeaways

- REST traces back to Tim Berners-Lee's 1990 WWW project (URI, HTTP, HTML, first server, first browser, first WYSIWYG editor) and Roy Fielding's 1993 scalability constraints (client-server, uniform interface [+4 sub-constraints], layered system, cache, stateless, code on demand), formalized in Fielding's 2000 PhD dissertation.
- REST = **Re**presentation (format: JSON/XML/HTML) + **S**tate (a resource's current attributes) + **T**ransfer (moving representations between client and server over HTTP).
- API URLs: `https://api.<domain>/v<n>/<plural-resource>`; resource path segments are **always plural**, even for single-item routes; no spaces/underscores in URLs — convert human text to a lowercase, hyphenated **slug** instead.
- **Idempotent**: GET, PUT, PATCH, DELETE (repeat calls cause no additional side effects). **Non-idempotent**: POST (each call can create a new resource/side effect). PATCH = partial update; PUT = full replace.
- Non-CRUD, business-logic-heavy actions (archive, clone, send-email) are modeled as **custom actions** via POST at `/{resource}/{id}/{action}`; their response code depends on whether the server actually created something (201) or not (200) — never assume a fixed code from the method alone.
- List endpoints always support **pagination** (`limit`/`page`, response envelope `data`/`total`/`page`/`totalPages`), **sorting** (`sortBy`/`sortOrder`, defaulting to `createdAt` descending), and **filtering** (arbitrary field-name query params) — all with sane server-side defaults so clients never have to pass "obvious" parameters.
- A list query with zero matches still returns **200** with an empty array; **404** is reserved for requests addressing one specific resource that doesn't exist.
- Design workflow: wireframes/requirements → identify resources (nouns) → design DB schema → identify CRUD actions per resource → design the API interface in a client tool (Insomnia/Postman/Swagger) *before* writing any implementation code.
- Cross-resource consistency (same field names, same casing — camelCase, same route conventions) and sane defaults are called out as hallmarks of a senior backend engineer; avoid abbreviations like `desc`.

---

*Method: transcript + storyboard sprite sheets fetched via yt-dlp; the 1080p60 video-only stream (format 299) was downloaded locally and exact frames were extracted at native resolution with PyAV, refining each timestamp by scanning ±window candidates for the cleanest, most complete frame (no compositing/occlusion removal was needed — the presenter's webcam overlay never covers the whiteboard or the API-client screen).*
