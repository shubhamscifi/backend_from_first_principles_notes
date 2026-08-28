# 6. What is Routing in Backend? How Requests Find Their Way Home

**Video:** [Sriniously — 6. What is Routing in Backend? How Requests Find Their Way Home](https://www.youtube.com/watch?v=SubuU1iOC2s)
**Channel:** Sriniously
**Duration:** 24:03 (1443s)
**Uploaded:** 2024-12-09
**Series:** "Backend from first principles", episode 6 — a direct continuation of the previous episode on HTTP methods ("in the previous video we talked about different HTTP methods and how they are important in the HTTP semantic").
**Views at capture time:** 83,747

**From the video description:** "In this video we understand what is routing, the concepts behind and what are some components of routing." The description also links a Discord community (`discord.gg/NXuybNcvVH`), carries the hashtags `#backend #nodejs #golang #softwareengineering`, and points to a side project, "Nerd out about the history of technologies here" (`fascinatingtechhistory.xyz`). No chapter markers were published on this video.

**Format:** this is a live-demo lecture, not a slide deck. The presenter alternates between two tools, both screen-recorded:
- **Excalidraw** (`excalidraw.com`) — a hand-drawn whiteboard used for the "what vs. where" concept diagrams at the start and end.
- **Burp Suite Community Edition v2024.8.5** — an HTTP proxy/inspection tool (window titled "Burp Suite Community Edition v2024.8.5 – Temporary Project", used on its Proxy → HTTP history tab) that logs every request/response fired from a demo web app. The presenter calls this tool "BB Suite" throughout — this is an auto-caption mishearing of **Burp Suite**, confirmed from the on-screen window title.
- A **Vite + React** demo app (browser tab titled "Vite + React", served at `[::1]:5173`, talking to a backend at `localhost:3001`) with one button (or input) per routing concept, used to fire pre-built requests: "Fetch Books" / "Post Book" (Static), "Fetch User 123" / "Fetch User 456" (Dynamic route with path params), a text box + "Search for query" (Query params), "Fetch Post 456 for User 123" (Nested route), "Fetch Products (v1)" / "Fetch Products (v2)" (Route versioning and deprecation), and "Fetch Products (v3)" (Catch-all route). These button labels and the app's section headings are read directly off the captured frames, not stated verbatim in the transcript.

Throughout the notes, plain quotation marks hold verbatim transcript text; everything else is paraphrase or describes what is visually on screen. See `transcript.md` for the full transcript and a list of auto-caption (ASR) quirks (e.g. "BB Suite" = Burp Suite, "goang" = Golang, "quy parameters" = query parameters).

---

## 1. Introduction — HTTP Methods vs. Routing: "What" vs. "Where" [0:00–2:02]

The video opens by connecting back to the previous lesson on HTTP methods. HTTP methods and routing are framed as two halves of the same request:

- HTTP methods express **"the what of a request"** — "your intent your action what do you want to do on that particular resource or what do you want to tell your server that your intention is whether you want to fetch some data or add some data or update some data or delete some data."
- Routing expresses **"the where of a request"** — "where do you want to send your intention where or which resource you want to perform your action or your intent on you need to tell the server where do you want to go."

Worked example: "you have a request and the method is get right your intention is fetching or getting some data from the server and your route path or the URL path is slash users and the server sends you an array of users." The method (GET) says *what* you want (to fetch), and the route (`/users`) says *where*/*what kind of data* — "this is the resource this is the route whatever you want to call it."

Putting the two together: "the combination of these two your intention your action and your route the URL parameters the address, the server takes this and this and Maps it to a particular Handler or a set of instructions and it performs all the business Logic the database operations and whatever is needed and returns you the data."

This gives the video's working definition of routing: **"routing is basically mapping URL parameters to a server side logic and that's all there is to it."**

**On screen:** an Excalidraw canvas. First just the word "Routing" is written out. Then a diagram builds up: a "GET / POST" bubble with an arrow to the word "Intent" (labeled "What" underneath), and a second arrow from the same bubble to the word "Routing" (labeled "Where" underneath). A second diagram then builds alongside it: a "GET" circle, an arrow to a "users" circle, and a small bracket/brace sketch (`[ ] {`) representing the array-of-users response, matching the spoken `/users` example.

![Excalidraw title card reading "Routing"](images/01_intro_title.jpg)
*[0:01] Opening title card on the Excalidraw whiteboard — just the hand-written word "Routing" before any diagram is added.*

![GET/POST intent vs routing diagram](images/02_what_where_diagram.jpg)
*[0:49] Excalidraw diagram: a "GET / POST" bubble arrows to "Intent" (labeled "What") and to "Routing" (labeled "Where") — the video's core what-vs-where framing.*

![GET users array diagram](images/03_get_users_array_diagram.jpg)
*[1:49] Second diagram building alongside the first: "GET" → "users" → a bracket/brace sketch representing the array-of-users response from the `/users` example.*

---

## 2. Meeting the Demo Setup and Static Routes [2:02–5:23]

**"Here we have our familiar BB Suite interface and we have a react app which we will use to demonstrate some of these routing Concepts."** The presenter fires a sequence of pre-built requests from the React app and inspects each one in Burp Suite's HTTP history / request-response panes.

**On screen (read from the frame):** the React app lists its demo buttons under headings that mirror the video's own topic order — "Static" ("Fetch Books", "Post Book"), "Dynamic route with path params" ("Fetch User 123", "Fetch User 456"), "Query params" (a text input pre-filled with "some value" + "Search for query"), "Nested route" ("Fetch Post 456 for User 123"), "Route versioning and deprecation" ("Fetch Products (v1)", "Fetch Products (v2)"), and further down, "Catch-all route" ("Fetch Products (v3)"). Burp Suite's Proxy → HTTP history starts out empty ("HTTP history is empty — this displays the history of all HTTP traffic sent between Burp's browser and your target applications, even while intercept is switched off").

**First request — GET /api/books:**
- Method = GET = "our intent or the action we want to perform."
- Route = `/api/books` — "books is called a resource and we'll learn more about resource when we study about rest API concepts, for now we can just assume this is a route."
- "For the sake of this demo we are just sending some fillers" — the actual payload doesn't matter, only the routing does. In general, though, "typically this is what happens: you send a request, the server does some kind of authentication if it's there, then it sends the data."
- On screen: Burp Suite logs `GET /api/books → 200`; the response body is an array of book objects — `{"id":1,"title":"Book 1","author":"Author 1"}`, `{"id":2,"title":"Book 2","author":"Author 2"}`, `{"id":3,"title":"Book 3","author":"Author 3"}`.

**Second request — POST /api/books, same route:**
- "The intention is post, the HTTP method is post, the route is still the same /api/books ... it creates another book or whatever the resources and it returns all the resources again in the response."
- "If you notice here in the previous request and in this request this route part is the same" — GET and POST were both sent to `/api/books`.
- On screen: Burp Suite logs an `OPTIONS /api/books → 204` (CORS preflight, fired automatically by the browser) immediately followed by `POST /api/books → 200`; the POST request headers show `Content-Length: 45`.

**Core concept — method + route as a composite key:** "what happens in the server is these two things, the method and the route, these two things are kind of a key which map to a particular Handler in the server. The server first checks what the method is, then it checks the route, and it concatenates these two and forms a unique routing logic — this is a unique path and this is another unique path, these two will never Clash — these methods, they differentiate between the two routes." In other words, `GET /api/books` and `POST /api/books` share the same route string but form two distinct (method, route) keys, so they can map to two different handlers without conflicting.

**Static routes, defined:** "the first two examples that we discussed, the /api/books for get and post, these kind of routing or routes are called Static routes ... why are they called static routes? For obvious reasons, because they don't have any variable parameters inside the route ... this part, /api/books, will stay consistent, this is a constant ... we are always going to use this string /api/books whenever we make the request, nothing changes in that, and it is always going to return this kind of response. That's why it's called a static route — it's a constant, or it's a particular string which never changes, and it always returns the same kind of data."

![Demo app and Burp Suite HTTP history, empty](images/04_demo_app_burpsuite_intro.jpg)
*[2:13] Left: the Vite + React demo app, listing its concept sections and buttons (Static, Dynamic route with path params, Query params, Nested route, Route versioning and deprecation). Right: Burp Suite's Proxy → HTTP history pane, still empty, before any button is clicked.*

![GET and POST /api/books annotated as the same route, different method](images/05_get_post_same_route.jpg)
*[4:14] The presenter circles the logged `GET → /api/books` and `POST → /api/books` entries in Burp Suite's history and draws arrows connecting them, illustrating that method + route together form the unique key that both static-route examples share a route but differ by method.*

---

## 3. Dynamic Routes and Path Parameters [5:23–9:09]

**"So in that case, what is a dynamic route? So let's fire these two requests now."**

**Demo request — GET /api/users/123:** "this is supposed to express the ID of the user. The application of this API endpoint is we can fetch details of one particular user using the ID of the user inside the route parameter. When we make this request the server can extract this particular ID from the route path and it can do whatever operation it wants to do — like fetching the user from the database and returning the details of the user. In this case we just... the server is just fetching the user ID and returning it in the response, to express that it got the user ID from the route."

On screen: the response body reads `{"message": "Dynamic route: User ID is 123"}`; Burp Suite logs `GET /api/users/123 → 200`, with request headers showing `Host: localhost:3001`.

**Server-side route matching (explained conceptually, not in real code — "in this video we are not going to get too much into the code, we just want to understand the concepts behind it"):** the presenter sketches a Handler call as `r.GET("/api/users/:id")` — narrated as: "let's say the Handler is called route, or let's say it's called R — R [dot] get. And in the matching part it is saying it's a string: slash API slash users slash colon ID." He explains the two halves: "this part matches the method in the server, and this part matches the route. So the server is saying: if any request with the method get, and with the route slash API slash users, and in the next part any kind of string — right, this [placeholder] ID — it basically means any kind of string that comes in this format routed to this Handler, whatever Handler is waiting to respond to that kind of route."

**Convention note:** "this convention you'll find in any kind of servers, it does not matter it's Java or python or nodejs or [Golang] rust, it does not matter, this [is] just a convention... this is what I've seen, the industry-wide practices [use] mostly colon (`:`), which says it's a dynamic parameter that the user is going to send in place of ID."

**Matching walkthrough:** for the actual request `/api/users/123` — "it matched with the get [method] ... and in the next part it matched the first /api, then the next one /users, and it's a string — right, it looks like a number, but in route parameters or in route paths, whatever — number, special characters, everything is converted into a string. So this thing gets inserted into this slot, this Dynamic parameter slot, which we are calling as ID."

**Readability argument (why this design is good):** "if you read it, it's clearly readable — right, you can read it like you're saying [fetch] me some data because it's get, and where is that data — that is in /api/user, and whose data is it — it is of the user with ID [123]. Right, it's clearly readable. That's the whole idea of REST APIs — because it provides a human readable construct to routing."

**Terminology:** "this is called a dynamic route, and the terminology that we use is: this part is called a route parameter or path parameter. That is something to remember — we have like two different types of parameters, that's a little confusing. One is these kinds of dynamic parameters, [which] are called path parameters, because they go right after the forward slash — right, it is part of the route, that's why they are called path parameters or route parameters."

![r.GET pseudocode and /api/users/123 request/response](images/06_dynamic_route_pseudocode.jpg)
*[7:22] Annotated over the Burp Suite request/response for `GET /api/users/123`: the pseudocode `r.GET(` / `"/api/users/:id"` with the `id` placeholder circled, illustrating server-side dynamic-route matching. Visible response: `{"message": "Dynamic route: User ID is 123"}`.*

---

## 4. Query Parameters — Definition and the Path-vs-Query Comparison [9:09–12:34]

**"The next one we have [is] query param[eters]."** The presenter types "some value" into the demo app's search box and fires the request.

**Demo request — GET /api/search?query=some+value:** "this is the method, and this is the route — right, this whole part is the route, basically the route is /api/search... this is the address that we want to go into, this is the part that server uses to match, including the method — and this route is the part the server uses to match it to some Handler, and it performs the logic and returns some data, which is not important. The thing to focus [on] here is the query part — here, the question mark, and the key and the value — this is called query parameter, that's the terminology."

On screen: Burp Suite logs `GET /api/search?query=some+value → 200`; the presenter circles `/api/search` and `?query=some+value` directly over the history entry.

**Why query parameters exist:** POST/PUT requests have a request body available for sending data ("we get to use the body and we can use the body to send some kind of data, send parameters that we want to attach into the request — we have some kind of container to send some user defined values into the server"). But **"in case of get request in rest API, get requests don't have a body"** — so if you want to send a value in a GET request, you need another mechanism.

**Comparison — could the search value instead be a path parameter?** The presenter contrasts this with the earlier `/api/users/123` example, where the path parameter is semantically meaningful: "the semantic meaning here is we want to fetch the details of a user whose ID is [123] — that is the semantic expression in the path parameter." He then poses the question for search: "if we want to call this API which is /api/search, and we want to say the search value is some random value that the user has typed into the input box — how do you want to send it? Let's suppose we want to send it in the path parameter — what will it look like? /api/search/some value." His verdict: **"technically, technically it's possible you can do this, but it's very hard to maintain, and it defeats the whole purpose of REST API — providing semantic expressions to API endpoints. It defeats the whole purpose. That's why we have this concept called query parameters."**

**Query parameter definition (formal):** **"in query parameters we can send a set of key value pairs in a request, typically we use it with get request because we don't have a body to send data in — so in get request we get these thing[s] called query parameters, which are key value pairs that we can send to the server ... to send some kind of metadata about the request."**

![Query parameter demo annotated](images/07_query_parameter_search.jpg)
*[10:07] `/api/search` and `?query=some+value` circled over the Burp Suite history entry for the fired `GET /api/search?query=some+value` request.*

![Path parameter vs query parameter comparison sketch](images/08_path_vs_query_comparison.jpg)
*[11:55] Below the query-parameter annotation, the presenter sketches the rejected alternative — `/api/search/some value` — to contrast the awkward path-parameter form against the cleaner query-parameter form used in the real demo.*

---

## 5. Query Parameters — Pagination Example [12:34–15:07]

Still under "query parameters," the presenter walks through their most common real-world use: **"a request about fetching paginated data — you want to [fetch] a list of books which are paginated."**

**Example endpoint:** `/api/books`, described as returning a JSON object where "inside data you have ... a list of, an array of, books, and it returns some ... set of metadata about the response," specifically **`total`, `current page`, and `total Pages`** ("it depends on the implementation but something like this"), plus a **`limit`** field.

**Worked numeric example:**
- Default limit: "let's say the limit is 20, there's some kind of default limit."
- The server "will send 20 books from the start" and reports the total book count: **"how many books are there in total — let's say 100 books."**
- Current page defaults to **page 1** ("what is the current page, which is the page one").
- Total pages: **"if you divide 100 by 20 it will be like five pages."** (100 ÷ 20 = 5)

**Client usage:** "the client can use these parameters — use this response metadata — to make the subsequent requests accordingly, according to the client's needs." Example of fetching the next page: **"in the next page it can do /api/books, and in the query parameter it can do page equals to two."** "Because by default the server send[s] the page one, we did not have to send any request, any query parameter, for the value of page or limit — but in the second request we want to tell the server that we want the response for page two, so in a get request we can send that information using query parameters."

**Other common uses of query parameters mentioned:** "usually APIs send different kinds of parameters in the query — for example, you want to filter by some user-defined parameter, [or] you want to sort it — what is the order you want to sort in, whether it is ascending or descending. All these kinds of information will go inside query parameters, in the form of key value."

**On screen:** annotations are layered over the `/api/books` request/response — labels for the `data` array (sketched as brackets), `total`, `page`, and `limit`, plus a `?page=2` example written near the route.

![Pagination metadata annotated over /api/books](images/09_pagination_metadata.jpg)
*[14:35] `/api/books` annotated with the pagination response fields discussed — `data` (array), `total`, current `page`, and `limit` — plus a `?page=2` query-string example for fetching the next page. Burp Suite's history (visible on the right) has by this point logged the GET/OPTIONS/POST `/api/books`, `GET /api/users/123`, `GET /api/users/456`, and the selected `GET /api/search?query=some+value` requests fired earlier in the demo.*

---

## 6. Nested Routes [15:09–18:43]

**"Next up we have [is] nested route[s]"** — with an immediate caveat: **"this is not really a type of routing, it's just a practice that you will see everywhere, because in REST APIs, for a semantic expression, we often have to resort to nesting — nesting different types of resources — and the nested route is typically the result of that."**

**Demo request — GET /api/users/123/posts/456.** The route is broken into: **"this is the static part of the route"** (`/api/users`), **"this is one Dynamic route parameter or path parameter"** (`123`), and **"this is the second Dynamic path parameter"** (`456`, after `/posts`).

The presenter builds up the semantic meaning one segment at a time, noting each prefix is itself a valid route seen earlier in the video ("we can stop at different phases here"):
1. **`/api/users`** (GET) — "this in itself is one route which we saw earlier, it returns a result ... it will return [a] list of all users, because that's [what] the Handler of that match is doing."
2. **`/api/users/123`** (GET) — "this is a unique route in itself, because we added a dynamic parameter, and in the server side it will see the get method and it will match with a different Handler — and that Handler will return the information of this user whose ID is [123]. So this is one level of nesting."
3. **`/api/users/123/posts`** (GET) — "now at this point what the server will see [is] a get method, and it will match with a Handler which returns all posts of a particular user, because we stopped here — and this expresses a different meaning altogether: we are fetching the posts of a user with ID [123], all the user's posts."
4. **`/api/users/123/posts/456`** (GET, the actual call fired) — **"what this is saying [is] we want to fetch data of user with ID [123]. What do we want to fetch? We want to fetch the posts — and not all posts, we want to fetch a particular post with the ID 456."**

On screen: the response body reads `{"message": "User 123 - Post 456"}`; Burp Suite logs `GET /api/users/123/posts/456 → 200`; the React demo page also prints the same response text directly under a "Response:" heading beneath its own buttons (not just visible in Burp Suite).

**Naming:** "for obvious reasons this is called a nested route, right, because we nest different types of information in different levels to express different semantic meanings, and it results in different kinds of responses."

**Closing note on the topic:** "that's all there is to it in nested routing — it's pretty convenient, and you will see it getting used pretty much everywhere if the API even has a medium level of complexity."

![Full nested route chain annotated](images/10_nested_route_full_chain.jpg)
*[18:30] `/api/users` → `/api/users/123` → `/api/users/123/posts/456` annotated in successive colors over the Burp Suite history, showing each nesting level. Visible: the request `GET /api/users/123/posts/456 → 200` and response `{"message": "User 123 - Post 456"}`; the React app's own "Response:" panel echoing the same message underneath its "Fetch Post 456 for User 123" button.*

---

## 7. Route Versioning and Deprecation [18:54–22:18]

**"Next up we have an interesting concept called route versioning and deprecation — so let's just fire these two APIs and we'll jump into the concept of that."**

**Demo requests — GET /api/v1/products and GET /api/v2/products:** "this looks pretty much like our earlier request, except it has this keyword which is V1 — it says API slash v1 slash products. And if you look at the second request, it says V2 — right, so this is called route versioning. It is a very common practice in API endpoints, servers which ha[ve] a REST API interface."

**Response comparison, field by field:**
- v1 response: "it has field data, and it has an array, and each array has an object JSON with **ID, name, price**."
- v2 response: "we have again data, and we have **ID, title, price**."
- "In the first one we had ID name price, in the second one we have ID title price ... and now it is a pretty trivial example."

On screen (v2 selected in Burp Suite), the actual response body reads: `{"data":[{"id":1,"title":"Product 1","price":100},{"id":2,"title":"Product 2","price":200}]}` — confirming the `title` field named in the transcript for v2 (the presenter states v1 used `name` in the equivalent field). Both `GET /api/v1/products → 200` and `GET /api/v2/products → 200` are visible in Burp Suite's history.

**Why version rather than just changing the shape in place?** The motivating scenario: "let's say you have an API endpoint and you are returning data in a particular format, right, and later on new requirements came in — let's say you were earlier serving a web app, and in the future you are serving a React Native app, right, an Android app or a Flutter app — for that entity, or that device, you had to change the response of your data."

- **Option A (the "first option"):** change the whole route, e.g. **`/api/new-products`**.
- **Option B (versioning, what's recommended):** "what you can do is you can add that to your versioning — you can say: in the version one of our API we were serving responses in this format, and new requirements came in, and in version two we are serving in this format."

**Two stated benefits of versioning over a brand-new route name:**
1. "It expresses your intention very clearly — you have the version one of response, and you have version [two] response."
2. "You did not have to change your whole route — you did not have to do /api/new-products."

**Deprecation workflow:** "using this versioning concept, you can even eventually deprecate v1 — you can, let's say, send a notice to your front-end engineers that after the v2 is released, v1 is deprecated. So in the next release all the engineers can eventually migrate to v2 — so they have this window, a particular window, where they have the opportunity to migrate the request endpoints to the v2 format, and eventually you will completely get rid of v1." (The transcript line immediately after this, "you'll make the V2 to V1," is garbled by auto-captioning and is not quoted verbatim here — in context the presenter is describing v1 eventually being fully retired once v2 is the only supported version.)

**Overall benefit:** "you have a very stable and complete workflow to add new structure to your API endpoints, add breaking changes to your API endpoints, using this workflow — and your engineers, your client[s], have [a] window where they have the opportunity to migrate into the new structure. That's the use of route versioning and deprecation."

![V1/V2 versioning annotated](images/11_route_versioning_v1_v2.jpg)
*[21:38] "V1" and "V2" labeled ellipses with `/api/v1/products` annotated over the request bar. The Burp Suite history entries `GET /api/v1/products → 200` and `GET /api/v2/products → 200` (selected) are visible; the v2 response shown is `{"data":[{"id":1,"title":"Product 1","price":100},{"id":2,"title":"Product 2","price":200}]}`.*

---

## 8. Catch-All Routes and Wrap-Up [22:18–24:03]

**"In the end we have something called catch all route[s]."**

**Demo request:** on screen, the React app's "Fetch Products (v3)" button fires **GET /api/v3/products** — a route the backend does not implement. (The transcript's spoken line at this point, "we are doing SL a/ V3 SL products," is an auto-caption mishearing; the actual URL requested — confirmed from Burp Suite's history and request pane — is `/api/v3/products`, i.e. the natural "next version that doesn't exist yet" following on from v1/v2.)

- **"At this point the server does not serve responses for this route, right — it does not have a[n] Handler, it does not cater to requests coming into this endpoint."**
- On screen: Burp Suite logs **`GET /api/v3/products → 404`**; the response body is **`{"message":"Route not found"}`**.

**General mechanism (how servers implement this):** "typically what the server will do is, in the end, after serving all the different routes and all the methods associated with those routes, in the end it will do is slash star [`/*`] — whatever request, after going through all the previous route matching algorithms, whatever request reaches here, this part, it will be mapped to a Handler, and that Handler will send a user-friendly message that this route which you are requesting — this route does not exist, [this] route [is] not found."

**Why bother with a catch-all handler:** **"instead of just sending a null response, which is the default Behavior if you don't do a catch all handling, we are just sending a user-friendly message to let the client know that we don't cater to this endpoint. That's all catch all route is about."**

**Closing summary of the whole episode:** **"with that we have covered pretty much all the concepts that one needs to know before diving deep into different kinds of routing, and all the components of routing — like query parameters, path parameters, and all the nested Dynamic parameters — and that's all, pretty much, you need to know to get into a backend code base and understand the routing parts and make changes to it and add new things."**

**On screen:** over the 404 response, the presenter draws a green-circled **"?"** with an arrow pointing toward a handler shape — a small diagram of "any unmatched request → wildcard `/*` handler → friendly not-found message." The video then closes on an Excalidraw outro title card: the word "Routing" circled with a colored loop, echoing the opening title card.

![Catch-all route 404 annotated](images/12_catchall_route_404.jpg)
*[23:38] `GET /api/v3/products` circled with a "?" → arrow → handler sketch over the Burp Suite request/response pane. Visible: `GET /api/v3/products → 404` in the history, request `GET /api/v3/products HTTP/1.1`, and response body `{"message":"Route not found"}`.*

![Outro title card](images/13_outro_title.jpg)
*[23:59] Closing Excalidraw title card — "Routing" circled with a colored loop, mirroring the opening title card from [0:01].*

---

## Key Takeaways

- **HTTP method = "what," route = "where."** A request's method (GET/POST/etc.) expresses intent/action; its route expresses which resource to act on. Routing is defined in this video as **"mapping URL parameters to a server side logic."**
- **Method + route form a composite key.** The server concatenates method and route to build a unique key per handler, so `GET /api/books` and `POST /api/books` can share a route string without clashing.
- **Static routes** are constant strings with no variable segments (e.g. `/api/books`) — same route, same behavior, every time.
- **Dynamic routes / path parameters** capture a variable segment of the path (conventionally written with a leading colon, e.g. `/api/users/:id`) into a named slot; all path segments are treated as strings regardless of their apparent type. The presenter describes this colon convention as consistent across Java, Python, Node.js, Golang, and Rust servers.
- **Path parameters carry semantic meaning** (e.g. identifying the specific user whose ID is 123) and are best used for identifying a specific resource — not for arbitrary values.
- **Query parameters** (`?key=value`) exist because GET requests have no body to carry data in; they're used for metadata like search terms, pagination (`page`, `limit`, `total`, `total pages`), filters, and sort order.
- **Pagination example numbers used in the video:** default `limit` = 20, `total` = 100 books, default `page` = 1, `total pages` = 100 ÷ 20 = 5; fetching page 2 is done via `/api/books?page=2`.
- **Nested routes** stack path segments to express hierarchical/semantic relationships (e.g. `/api/users/123/posts/456` reads as *post 456 belonging to user 123*); each prefix along the way can be its own valid, independently meaningful route.
- **Route versioning** (`/api/v1/...` vs `/api/v2/...`) lets a breaking change to a response shape ship alongside the old shape, rather than forcing a brand-new route name; it pairs with a **deprecation window** so clients can migrate before the old version is retired.
- **Catch-all / wildcard routes** (conventionally `/*`, matched last, after every other route) turn an unmatched request into a deliberate, user-friendly 404 response (e.g. `{"message":"Route not found"}`) instead of a silent/null default.
- The video used a Vite+React demo app instrumented with one button per concept, inspected live through Burp Suite's HTTP history/proxy — not application code — since "in this video we are not going to get too much into the code, we just want to understand the concepts."

---

*Method note: frames were captured locally — the 1080p60 video-only stream (yt-dlp format `299`) was downloaded and exact-timestamp frames were extracted with PyAV (`frame_tools.py extract`/`scan`), after using the storyboard sprite sheets and full transcript to identify the most complete state of each hand-drawn/annotated diagram before it was erased or overwritten.*
