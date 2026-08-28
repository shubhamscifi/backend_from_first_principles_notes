# 5. Understanding HTTP for backend engineers, where it all starts

**Video:** [Understanding HTTP for backend engineers, where it all starts](https://www.youtube.com/watch?v=a3C1DMswClQ)
**Channel:** Sriniously
**Series:** *Backend from First Principles* (video 5 of 25)
**Duration:** 78:13 (4693s) · **Uploaded:** 2024-09-27 · **Views at capture time:** 232,109

**Description (author-provided):**
> In this video we do a deepdive of all the components and responsibilities of HTTP in a typical backend application.

The video is a screen-recorded lecture: the presenter draws/types on an [Excalidraw](https://excalidraw.com) canvas for theory, and switches to a small webcam PiP in the corner throughout. For every practical concept he runs a live demo captured through **Burp Suite** (an HTTP-intercepting proxy) alongside Chrome DevTools, against small example frontend/backend apps built for the video. He explicitly avoids showing any application code or naming a language/framework: *"we won't be looking at any code... it does not matter what language the server is written in what framework it is written in... it can be implemented in any language."*

## Notes on this capture

- Section boundaries below follow YouTube's own author-provided chapter markers (authoritative), occasionally split further where the canvas covered more than one sub-topic.
- The **General Headers** category (`Date`, `Cache-Control`, `Connection`) is documented in prose only — on screen it appeared isolated between two richer, image-worthy panels (Request Headers, then Representation/Security Headers) and was itself only three short words.
- The **"Persistent connections and keep-alive"** chapter is a single title-card on screen for its full ~2 minutes (no diagram/demo beyond the text), so it has no dedicated screenshot.
- The theory diagrams for CORS use illustrative placeholder domains (`example.com` / `api.anotherdomain.com`), while the live Burp Suite demo actually runs against `http://[::1]:5173` (frontend, IPv6 loopback + Vite's default port) and `http://localhost:3001` (API) — both are noted where relevant since they differ from the diagram's example domains.
- Quotes are verbatim from the auto-generated transcript (`transcript.md`); ASR mis-transcriptions (e.g. "course" for "CORS", "important" for "idempotent") are listed once in that file's header and silently paraphrased around elsewhere rather than "corrected" inside quotation marks.

---

## [0:00 – 0:15] Intro

Cold open: *"backend is huge and if we start discussing every single component that could be part of it we will be stuck here for years so what we will do is we will only discuss those topics which are used in majority of the code bases let's say 90% of them."* With that framing, the video moves straight into HTTP.

## [0:15 – 5:46] HTTP intro

HTTP is introduced as **"the medium through which our browsers talk to our servers either to send data or to receive data from it,"** one of several client/server communication protocols but the most widely used. Two ideas are called out as being "at the heart of" HTTP: **statelessness** and the **client-server model**.

### Statelessness

- Definition: **"it has no memory of past interactions so each HTTP request carries all the necessary information for the server to process it, such as headers or URLs and methods... and after the server responds it forgets about the request."** A second request from the same client is treated as a brand-new, unrelated event.
- This implies **self-contained requests**: since the server remembers nothing, every request must carry everything needed (e.g. authentication tokens, session info). Example given: fetching a user profile requires the client to send credentials (cookies/tokens) on *every* request.
- Benefits of the stateless model:
  - **Simplicity** — the server doesn't need to store session information, avoiding extra resources/complexity.
  - **Scalability** — requests can be distributed across multiple servers easily since no single server has to track a session; if a server crashes, no client state is lost because none was being held.
- Because HTTP itself is stateless, developers layer state-management techniques on top — **cookies, sessions, tokens** — for continuity where it's needed (logins, shopping carts). The video flags these as topics for later in the series.

### Client-server model

- The **client** (typically a browser or an application) initiates communication by sending a request, and is responsible for providing everything the server needs (resource URL, headers, etc.).
- The **server** hosts resources (websites, APIs, other content), waits for incoming requests, and on receiving one processes it and sends back an appropriate response — "a web page or data or error message or a Json file or a text file or any other kind of content."
- Rule to remember: **"communication is always initiated by the client to get some kind of response by the server."**
- HTTP vs HTTPS: for the purposes of this series they're treated as interchangeable — **"https, to oversimplify it, is just a more secure version of HTTP... with more security features like encryption and security certificates or TLS,"** which borders on network engineering and is out of scope here.

![Client-server model diagram: a green "Client" computer icon connected by lines to a blue "Server" computer icon](images/01_client_server_model.jpg)
*[2:45] Excalidraw canvas — "2. Client-server model" with the Client/Server diagram.*

### Transport layer and the OSI model

- To send/receive anything, client and server must first establish a connection mechanism. HTTP itself **"does not require the underlying transport protocol to be connection based, it only requires it to be reliable and not lose messages — at minimum presenting an error in such cases."**
- Of the two most common transport protocols (TCP and UDP), **TCP is considered more reliable**, so HTTP relies on the (connection-based) TCP standard.
- The **OSI model** is introduced as the reference model for network layers; backend engineers mostly live in **Layer 7, the Application layer**. Lower-layer concerns — the **TCP 3-way handshake**, TLS encryption — are flagged as network-engineering rabbit holes: *"it's good to know about those but if we start exploring those it'll be a rabbit hole."*

![The 7 Layers of OSI diagram: Application (7), Presentation (6), Session (5), Transport (4), Network (3), Data Link (2), Physical (1), with Transmit Data / Receive Data arrows](images/02_osi_model.jpg)
*[5:21] "The 7 Layers of OSI" — Application(7)/Presentation(6)/Session(5)/Transport(4)/Network(3)/Data Link(2)/Physical(1), flanked by Transmit Data and Receive Data arrows.*

## [5:46 – 7:29] Evolution of HTTP

- **HTTP/1.0** — each request opened a brand-new connection: *"this led to inefficiencies since a connection had to be established and closed for every request and response, which slowed performance."*
- **HTTP/1.1** — introduced **persistent connections**, allowing multiple requests/responses over the same already-established TCP connection, significantly improving performance. Also added **chunked transfer encoding** and better caching mechanisms.
- **HTTP/2.0** — introduced **multiplexing** (multiple requests/responses over a single connection), uses **binary framing** instead of text, supports **header compression** (HPACK, mis-transcribed as "Edge pack" in the captions), and **server push** (servers can send resources before the client requests them).
- **HTTP/3.0** — built on **QUIC** ("quick protocol" in the captions), a transport-layer protocol over **UDP** instead of TCP: faster connection establishment, reduced latency, better handling of packet loss. It continues to support multiplexing **"without head-of-line blocking, which is still an issue in HTTP 2.0."**
- Takeaway for backend purposes: *"all we need to remember is that from all these discussions... client and servers established some kind of network connection and messages are sent and received."*

![Evolution of HTTP graphic: five silhouettes evolving from ape to upright human, labeled HTTP/0.9 (1991), HTTP/1.0 (1996), HTTP/1.1 (1997), HTTP/2 (2015), HTTP/3 (2019), next to the Client-Server diagram](images/03_evolution_of_http.jpg)
*[6:53] "Evolution of HTTP — Where are we?" meme graphic with the five HTTP versions and their years, next to the Client/Server diagram and the top of the OSI diagram.*

## [7:29 – 9:09] HTTP messages

A **request message** is sent by the client; a **response message** is received by the client from the server. The presenter intentionally picked a message with extra parameters *"so that we can cover different different components one by one."*

Request message anatomy: **request method**, **resource URL**, **HTTP version** ("HTTP version 1.1, which is currently the most used one"), **Host** (the front end's domain), then the **headers**, a **blank line** signalling headers are over, and the **request body**.

Response message anatomy: **HTTP version**, **status code** and its value ("the status code 200 means okay"), **response headers**, a blank line, and the **response body**.

![Full REQUEST/RESPONSE example on the Excalidraw canvas: a PUT request with headers and JSON body on the left, a 200 OK response with headers and JSON body on the right](images/04_http_message_format.jpg)
*[8:56] REQUEST (`PUT /api/users/12345 HTTP/1.1`, `Host: example.com`, `User-Agent`, `Content-Type: application/json`, `Content-Length: 123`, `Authorization: Bearer …`, `Accept`, `Accept-Encoding`, `Connection: keep-alive`, `Referer`, `Cookie`, then a JSON body with firstName/lastName/email/age) alongside RESPONSE (`HTTP/1.1 200 OK`, `Date`, `Content-Type`, `Content-Length: 85`, `Server: Apache/2.4.41 (Ubuntu)`, `Cache-Control: no-store`, `X-Request-ID`, `Strict-Transport-Security`, `Set-Cookie`, `Vary: Accept-Encoding`, `Connection: keep-alive`, then a JSON success body).*

## [9:09 – 11:22] Why do we need HTTP headers

Headers are first defined simply as **"key value pairs of different different parameters that is sent over request or received over a response."** The natural question: why not just put all this information in the URL or the body, why create a separate section for it?

The presenter answers with a real-life analogy — parcels: *"we send parcels... the address, the phone number of the recipient, and different details, the state, the pin code and all of these things — do we keep it inside the package or do we write it on top? And we write it on top,"* because whoever is moving the parcel through the different modes of transmission needs to read that metadata quickly, without opening the package every time just to check the recipient's address. **"Keeping the metadata... on top of the parcel gives a quick way of checking different metadata about the package — HTTP headers can be thought of as something like that, but they have more uses."** (This section reuses the request/response diagram above; no separate screenshot.)

## [11:22 – 16:23] Types of HTTP headers

Four categories are drawn out on the canvas one at a time:

- **Request Headers** — sent client → server, describing the request itself: `User-Agent` (identifies the client — browser, Postman, a server, a mobile app), `Authorization` (credentials such as a bearer token, to identify the user), `Cookie`, `Accept` (expected content type — JSON, text, HTML). *"Request headers help server understand the client's environment, its preferences, and its capabilities."*

![Request Headers list on the Excalidraw canvas: User-Agent, Authorization, Cookie, Accept](images/05_request_headers.jpg)
*[11:58] "Request Headers" — User-Agent, Authorization, Cookie, Accept.*

- **General Headers** — used in *both* requests and responses, metadata about the message itself: `Date`, caching directives (e.g. `Cache-Control` — no-cache / max-age), and `Connection` (keep-alive or close). No dedicated screenshot (see note above); it appeared alone on screen at roughly 12:12–12:27 before the canvas panned on to the next category.

- **Representation Headers** — describe the representation of the transmitted resource, whether request body or response: `Content-Type` (media type — JSON or HTML), `Content-Length` (size in bytes), `Content-Encoding` (e.g. gzip, deflate), `ETag` (a unique identifier, mostly used for caching). *"Representation headers provide information about the body of the message... ensuring the clients and servers know how to interpret and process request or the response."*

- **Security Headers** — enhance security by controlling behaviors like content loading, cookies, and encryption:
  - `Strict-Transport-Security` (**HSTS**) — ensures the client only talks to the server over HTTPS, preventing protocol-downgrade attacks.
  - `Content-Security-Policy` (**CSP**) — restricts where content like JS/CSS/images can load from, helping prevent cross-site-scripting (XSS) attacks.
  - `X-Frame-Options` — prevents the page being embedded in an iframe, mitigating clickjacking.
  - `X-Content-Type-Options` — stops the browser guessing the MIME type, preventing MIME-type-sniffing attacks.
  - `Set-Cookie` with `HttpOnly`/`Secure` flags — makes cookies inaccessible to JavaScript and ensures they're only sent over HTTPS.

![Representation Headers list (Content-Type, Content-Length, Content-Encoding, ETag) next to Security Headers list (Strict-Transport-Security (HSTS), Content-Security-Policy (CSP), X-Frame-Options, X-Content-Type-Options, Set-Cookie)](images/06_representation_security_headers.jpg)
*[13:04] "Representation Headers" (Content-Type, Content-Length, Content-Encoding, ETag) alongside "Security Headers" (Strict-Transport-Security (HSTS), Content-Security-Policy (CSP), X-Frame-Options, X-Content-Type-Options, Set-Cookie).*

Two overarching ideas about headers, discussed with the canvas showing "Extensibility" and "Remote Control" (no separate screenshot — short text labels):

- **Extensibility** — *"HTTP is highly extensible because headers can be easily added or customized without altering the underlying protocol."* Examples: security enhancements (HSTS, forcing secure connections), custom headers developers invent for their own app (e.g. `X-Custom-Header`), and content-negotiation headers (`Accept`, `Accept-Language`, `Accept-Encoding`) letting servers serve different content versions per client preference.
- **Remote control** — *"HTTP headers act as kind of a remote control on the server side — they allow the client to send instructions or preferences to the server, influencing how the server responds or processes requests."* Examples: content-type negotiation (client asks for HTML or JSON via `Accept`, server complies), caching/expiration control (`Cache-Control`/`Expires`), and authentication (`Authorization` influencing access-control decisions).

## [16:23 – 18:03] HTTP methods

HTTP methods exist to represent different kinds of actions a client can request on a server. **"Instead of every request doing the same thing, methods define the intent"** — the keyword being *intent* — giving clear semantic meaning to each action type.

- **GET** — fetch data; **"should not modify anything on the server."**
- **POST** — create data; has a request body (*"how else would you send the user data to the server?"*).
- **PATCH** — update data, e.g. updating a name on a user's profile page; has a request body. *"PATCH can be thought of as an append action or a selective replacement."*
- **PUT** — also updates data, but **completely replaces** the previous instance with whatever comes in the request body, unlike PATCH's selective update. *"Even though a lot of times developers use PUT when they should be using PATCH and go against the semantics — so the thumb rule is always use PATCH unless you have a specific use case for PUT."*
- **DELETE** — deletes a resource from the server.

![HTTP methods listed on the canvas: GET (green), POST (blue), PUT (orange), PATCH (orange), DELETE (pink), with the word "Intent" circled below](images/07_http_methods.jpg)
*[17:09] GET, POST, PUT, PATCH, DELETE, with "Intent" circled underneath — the core idea that methods encode the intent of an interaction.*

## [18:03 – 20:07] Idempotent vs non-idempotent

**Idempotent** methods can be called multiple times and produce the same result each time:
- **GET** — fetching data repeatedly shouldn't change anything; the data returned should be the same.
- **PUT** — completely replaces the resource, so replacing old with new repeatedly still lands on the same end state.
- **DELETE** — a resource can only really be deleted once; *"you cannot perform the action multiple times and expect different results — the result will always be the same, the resource can only be deleted once."*

**Non-idempotent**: **POST** is generally non-idempotent because *"once you submit a request to create some data... a user can create a note using your app... the first time they submit the request... a new note is created, and when they do it a second time we create a new note — there are two different results for the same kind of request."*

![Idempotent vs Non-idempotent diagram: GET, PUT, DELETE listed as idempotent with a checkmark-style arrow; POST marked with a crossed-out symbol as non-idempotent](images/08_idempotent_diagram.jpg)
*[19:38] "Idempotent vs Non-idempotent" — GET, PUT, DELETE grouped as idempotent; POST marked (crossed out) as the non-idempotent method.*

## [20:07 – 29:44] OPTIONS method and CORS workflow

The **OPTIONS** method is introduced as one you'll rarely use directly as a developer, but will see in the browser network tab as **pre-flight requests**. It's used to fetch a server's capabilities for a cross-origin request, i.e. **CORS** (Cross-Origin Resource Sharing).

- Browsers enforce a **same-origin policy** by default, restricting web pages from making requests to a domain different from the one serving the page.
- **CORS** is *"a security mechanism enforced by browsers to control how web applications interact with resources hosted on different domains... without CORS, browsers block the request made from a web application running on one origin like example.com to a different origin like api.example.com, for security reasons. CORS allows servers to specify who can access their resources and how."*
- There are two flow types: a **simple request** flow and a **preflighted request** flow.

### Simple request flow

Example: frontend at `example.com`, API at `api.example.com` (illustrative domains), a GET request.
1. The browser automatically adds an **Origin** header to the outgoing request.
2. Simple methods are **GET, POST, or HEAD**.
3. The server checks the Origin header against its CORS policy; if allowed, it includes an **Access-Control-Allow-Origin** header on the response.
4. The browser inspects the response: if `Access-Control-Allow-Origin` matches the client's domain, or is `*` (allow all origins), the browser lets the response through to the requesting JavaScript.
5. If the server's response is missing that header (didn't allow the domain), the browser **blocks** the response — visible in the console/network tab as a CORS error.

![Simple request flow diagram: example.com / api.example.com domains, a GET request in green, and two possible 200 OK JSON responses — one without an Access-Control-Allow-Origin header, one with it](images/09_cors_simple_request_flow.jpg)
*[24:00] "Simple request" flow: `GET /api/products/123 HTTP/1.1` with `Host`, `Origin: https://example.com`, `Accept` — next to two possible responses, one plain `200 OK` (blocked case, no CORS header) and one `200 OK` with `Access-Control-Allow-Origin: https://example.com` (allowed case).*

### Preflighted request flow

A cross-origin request is treated as needing a **pre-flight** OPTIONS request first if it is cross-origin **and** any one of these three conditions holds:

![Preflighted Request conditions listed as text: method is not GET/POST/HEAD; request includes non-simple headers; Content-Type other than the three simple types](images/10_cors_preflight_conditions.jpg)
*[24:55] "Preflighted Request" — "The method is not GET, POST, or HEAD (e.g., PUT, DELETE)." / "The request includes non-simple headers (like Authorization, X-Custom-Header)." / "The request has a Content-Type other than application/x-www-form-urlencoded, multipart/form-data, or text/plain."*

The presenter notes that JSON APIs almost always trigger this: *"if you are a frontend engineer or a backend engineer you know that mostly we deal with Json data — so most of our requests are considered as preflighted requests."*

The pre-flight request itself is an **OPTIONS** request, sent *before* the real request, carrying no body — **"just a general inquiry to the server about its capabilities."** It asks (via `Access-Control-Request-Method` and `Access-Control-Request-Headers`) whether the intended method/headers are supported for that route.

If the server handles CORS correctly, it responds **204 No Content** with four key headers:
1. **Access-Control-Allow-Origin** — the allowed client domain (or `*`).
2. **Access-Control-Allow-Methods** — e.g. `PUT, DELETE`.
3. **Access-Control-Allow-Headers** — e.g. `Authorization`.
4. **Access-Control-Max-Age** — e.g. `86400` (seconds) — tells the browser not to re-run the pre-flight for this route again for that period: *"don't make any more pre-flight requests to me... this saves some bandwidth for both our servers and clients."*

If the server doesn't respond with these, the real request never gets sent — the browser blocks it outright at the pre-flight stage. Only once all four checks pass does the browser fire the actual original request, and the server responds to it normally.

![Full OPTIONS preflight request/response example: OPTIONS /api/resource with Access-Control-Request-Method/Headers, and a 204 No Content response with all four Access-Control-Allow-* headers plus Access-Control-Max-Age: 86400](images/11_cors_preflight_request_response.jpg)
*[28:45] `OPTIONS /api/resource HTTP/1.1` with `Access-Control-Request-Method: PUT` and `Access-Control-Request-Headers: Authorization`, answered by `HTTP/1.1 204 No Content` with `Access-Control-Allow-Origin: https://example.com`, `Access-Control-Allow-Methods: PUT, DELETE`, `Access-Control-Allow-Headers: Authorization`, `Access-Control-Max-Age: 86400`.*

## [29:44 – 38:51] CORS demo with Burp Suite

Demo tool: **Burp Suite** — *"a tool... used by ethical hackers... primarily what we are going to use it for is HTTP intercepting or visualizing HTTP traffic."* The demo app has a "Simple Request" button and a "Preflighted Request" button, run against a real frontend/API pair.

**Demo 1 — Simple request, success.** The frontend runs at `http://[::1]:5173` and the API at `http://localhost:3001` — different ports on localhost, so the browser still treats it as cross-origin. The server's response includes `Access-Control-Allow-Origin: http://[::1]:5173` (plus `Vary: Origin`), so the browser lets the JSON product data through and the page renders it.

![Burp Suite HTTP history and request/response panes: GET /api/products/123, response 200 OK with Access-Control-Allow-Origin and the product JSON body, next to the frontend's "Simple Request" / "Product Details" panel](images/12_cors_demo_simple_success.jpg)
*[32:23] Successful simple request — `GET /api/products/123 HTTP/1.1`, `Origin: http://[::1]:5173`; response `HTTP/1.1 200 OK` with `Access-Control-Allow-Origin: http://[::1]:5173`, `Vary: Origin`, and the product JSON.*

**Demo 2 — Simple request, blocked.** The presenter removes the `Access-Control-Allow-Origin` header from the server, disables the cache, and refires the same request. This time the response comes back with **no** CORS header, and the browser blocks it: Chrome's Network tab shows the request's status literally as **"CORS error"** (type `fetch`, size `0 B`). *"The browser blocked this response... why? Let's inspect this request and response... the server does not return an Access-Control-Allow-Origin header, and for that reason the browser has blocked the request because of a CORS error."*

![Same request as before but the response now lacks Access-Control-Allow-Origin; Chrome DevTools Network tab shows a row with status "CORS error"](images/13_cors_demo_blocked.jpg)
*[34:47] Blocked case — identical `GET /api/products/123` request, but the `200 OK` response now has no `Access-Control-Allow-Origin` header; the Network tab row for the request reads **Status: "CORS error"**.*

**Demo 3 — Preflighted request.** CORS is re-enabled; the "Preflighted Request" button fires a PUT. The browser automatically sends the OPTIONS pre-flight first. Walking through the response: **204 No Content**, `Access-Control-Allow-Origin: http://[::1]:5173`, `Access-Control-Allow-Methods: GET,POST,PUT,DELETE`, `Access-Control-Allow-Headers: Content-Type,Authorization`, and `Access-Control-Max-Age: 0` — deliberately set to zero **"for testing purposes... because if you cache this for, let's say, 5 minutes, then [no more] preflight requests would be fired."** Only after this succeeds does the browser send the real PUT request (with the `Authorization` header and JSON body), and the server responds with its normal success body ("Resource updated successfully").

![Burp Suite history showing the OPTIONS pre-flight followed by the PUT request; full pre-flight response with all four Access-Control-Allow-* headers and Access-Control-Max-Age: 0](images/14_cors_demo_preflight.jpg)
*[38:00] Pre-flight `OPTIONS /api/resource` (`Access-Control-Request-Method: PUT`, `Access-Control-Request-Headers: authorization,content-type`) answered `204 No Content` with `Access-Control-Allow-Methods: GET,POST,PUT,DELETE`, `Access-Control-Allow-Headers: Content-Type,Authorization`, `Access-Control-Max-Age: 0` — followed in the history list by the real `PUT /api/resource`, and the frontend showing "Resource updated successfully."*

## [38:51 – 52:20] Response status codes

**Why they exist:** *"HTTP response codes exist to communicate the result of a request in a standardized way — you can just look at the response code and see whether the request was successful or not, or what is the state of the server, without looking into the body."* They let clients react without guessing: e.g. see 401 and log the user out asking them to log in again; see 400 and prompt the user to fix and resubmit their form. They're also **standardized across all languages/frameworks** — *"it does not matter whether you are making a server in python or golang or rust or JavaScript or ruby, you have to follow this standard."* Before status codes, clients had to guess the outcome from the response content, causing inconsistency and inefficiency.

Status codes are three-digit numbers; the first digit sets the category: **1xx Informational, 2xx Success, 3xx Redirection, 4xx Client error, 5xx Server error.**

![Status code categories on the canvas: 1xx Information, 2xx Success, 3xx Redirection (with 301, 302, 304 annotated), 4xx Client error, 5xx Server error](images/15_status_codes_1xx_3xx.jpg)
*[45:14] Categories with the 2xx (200, 201, 204) and 3xx (301, 302, 304) codes annotated: 1xx=Information, 2xx=Success, 3xx=Redirection, 4xx=Client error, 5xx=Server error.*

**1xx — Informational** (rare in day-to-day work):
- **100 Continue** — server received the headers and the client can proceed to send the body; commonly used for large uploads (client sends headers first, waits for `100 Continue`, then sends the rest of the body).
- **101 Switching Protocols** — server is switching protocols as requested, e.g. upgrading from HTTP to WebSocket.

**2xx — Success:**
- **200 OK** — the most common code; request succeeded and the server is returning the requested resource or has performed the requested action (e.g. a successful GET).
- **201 Created** — request fulfilled and resulted in creation of a new resource (e.g. a POST / new form submission).
- **204 No Content** — request succeeded but there's no content to return (seen already in the CORS pre-flight response; also common for DELETE — "you've deleted it but there is no content to return").

**3xx — Redirection:**
- **301 Moved Permanently** — resource permanently moved to a new URL; future requests should use the new one. Example: a route `/user` is renamed to `/person` — add a 301 redirect from the old route to the new one to keep old clients/apps working.
- **302** (temporary redirect / Found) — resource is temporarily at a different URL, but the client should keep using the *original* URL for future requests. Example: redirecting a route to a different UI for a marketing campaign "for a couple of hours," without permanently changing the canonical route.
- **304 Not Modified** — the resource hasn't changed since the client last requested it; used together with a conditional GET (via ETag) for efficient caching — *"it just says that it is not modified, so you should keep using your old response, the cached response."*

**4xx — Client errors** ("as a backend engineer I think you will mostly deal with these errors"):
- **400 Bad Request** — invalid or illogical data in the request, e.g. expecting a number but the client sends an array or string, or expecting an email but getting a phone number.
- **401 Unauthorized** — the request requires authentication but the client failed to provide valid credentials, or isn't authenticated at all (e.g. an expired or missing JWT).
- **403 Forbidden** — the server understood the request but refuses to authorize it, even for an authenticated client, e.g. **"you are user A and you are trying to delete a resource of user B."**
- **404 Not Found** — *"I think this is the most famous status code"* — the requested resource is unavailable, either because the URL is wrong or the resource was deleted.
- **405 Method Not Allowed** — an invalid HTTP method was used for a resource, e.g. trying PUT on a route that only accepts GET or POST; **"this often happens because of typos"** (sending PATCH instead of PUT, or PUT instead of POST).
- **409 Conflict** — e.g. an app requires unique folder names; a POST to create a folder that already exists returns 409 so the client knows to try a different name.
- **429 Too Many Requests** — used for rate limiting, e.g. a server configured to allow at most 60 requests per client per second; exceeding it returns 429.

**5xx — Server errors:**
- **500 Internal Server Error** — an unexpected server condition, e.g. an unhandled exception; used instead of hanging or returning an empty response.
- **501 Not Implemented** — the server doesn't support the requested method/functionality yet, "but it plans to [add it] soon."
- **502 Bad Gateway** — commonly seen with proxies like Nginx: a reverse proxy / load balancer's upstream server returned an invalid response. Not usually returned intentionally by app code — handled by proxies and load balancers.
- **503 Service Unavailable** — the service is temporarily unable to handle requests (high traffic, or maintenance); the client should retry later.
- **504 Gateway Timeout** — similar to 502, but specifically means the upstream server failed to respond within the timeout period, e.g. Nginx got no response from the origin server in time.

![Full 4xx and 5xx lists on the canvas: Client error 4xx (400, 401, 403, 404, 405, 409, 429), Server error 5xx (500, 501, 502, 503, 504) with 500 and 503 circled](images/16_status_codes_4xx_5xx.jpg)
*[51:59] Complete "Client error" 4xx list (400, 401, 403, 404, 405, 409, 429) next to the complete "Server error" 5xx list (500, 501, 502, 503, 504, with 500 and 503 circled).*

## [52:20 – 55:20] Response status codes demo

A dedicated "HTTP Status Code Demonstration" app fires requests against endpoints for each code and shows the mock JSON responses: **200 OK**; **201 Created** ("the resource was created successfully"); **400 Bad Request** ("bad request... missing required data"); **401 Unauthorized** (missing/expired/invalid token); **403 Forbidden** ("you do not have access"); **404 Not Found** ("not found, the requested resource could not be found"); **409 Conflict** ("resource already exists"); **500 Internal Server Error** (the server deliberately withholds detail here — *"without letting the client know too much of the information, for security reasons"*); **503 Service Unavailable** ("please try again later").

![HTTP Status Code Demonstration app: sidebar of buttons for 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 500 Internal Server Error, 503 Service Unavailable; main panel shows the 400 Bad Request example](images/17_status_codes_demo.jpg)
*[53:54] The demo app's endpoint buttons, with `POST /api/bad-request` selected: response `HTTP/1.1 400 Bad Request`, body `{"error":"Bad Request: Missing required data","statusCode":400}`.*

## [55:20 – 62:29] HTTP caching

**Definition:** *"HTTP caching is a technique to store copies of responses for reuse, reducing the need to repeat requests to the server. This improves load time, reduces bandwidth, and decreases server load"* — the client reuses old data if it hasn't changed, instead of re-downloading it.

Walking through the "HTTP Caching Demo" app's request cycle:

1. **First fetch.** The server responds `200 OK` with three headers that matter for caching:
   - `Cache-Control: max-age=10, public` — cache this resource for a maximum of 10 seconds.
   - `ETag: 3141` — a hash of the response (a plain number here "for the sake of this example," but *"ETags are usually hashes... computed from a response"*).
   - `Last-Modified: Fri, 27 Sep 2024 13:48:33 GMT` — when the resource was last modified.

![First caching request/response: Cache-Control: max-age=10, public; ETag: 3141; Last-Modified header, plus the JSON body](images/18_caching_demo_initial.jpg)
*[57:50] Initial `GET /api/resource` → `200 OK`, `Cache-Control: max-age=10, public`, `ETag: 3141`, `Last-Modified: Fri, 27 Sep 2024 13:48:33 GMT`, body `{"content":"This is the updated resource content.", ...}`.*

2. **Second fetch (unchanged resource).** The client now sends `If-None-Match: 3141` and `If-Modified-Since: <same date>`: *"if the ETag... is not the same as this one which we have with us in the browser, or if the request has been modified after this... then send us the updated resource, otherwise I will just use my cached version."* Since nothing changed, the server replies **304 Not Modified** — the client reuses its cached copy.

![Conditional GET with If-None-Match: 3141 and If-Modified-Since, answered with 304 Not Modified](images/19_caching_demo_304.jpg)
*[59:05] `GET /api/resource` with `If-None-Match: 3141`, `If-Modified-Since: Fri, 27 Sep 2024 13:48:33 GMT` → `HTTP/1.1 304 Not Modified`; frontend shows "Resource not modified, using cached version."*

3. **Update the resource.** The client fires an update request (a POST is used in the demo for simplicity — *"ideally we should have done a patch request or put request"*). The server responds `200 OK` with a **new** `ETag: 2943`. The next GET is still sent with the **old** ETag (3141); since the resource has since changed, the server responds `200` (not `304`) with the fresh content and the new ETag (2943). A further fetch using the now-current ETag (2943) correctly gets `304 Not Modified` again.

![Update request followed by a GET carrying the stale ETag, answered 200 OK with a fresh ETag 2943](images/20_caching_demo_update.jpg)
*[60:48] After updating the resource, a `GET` sent with the old `If-None-Match: 3141` still gets `HTTP/1.1 200 OK` (not 304) because the resource changed — response carries the new `ETag: 2943`, `Last-Modified: Fri, 27 Sep 2024 13:55:52 GMT`, and the updated content.*

**Caveat:** manually implementing ETag-based caching gets complicated in production, since the server has to manage every ETag correctly — *"if by mistake [it] forgot to update an ETag... the client will continue to use the cached version with the outdated resource, which is not a good idea."* The presenter points to **React Query** as a modern alternative — *"a complete client-side caching [solution], so the client has the complete power over when it wants to use a cached resource and when it wants to refetch... a much better solution compared to the traditional HTTP-based caching"* — while noting plain HTTP caching is still fine for simple use cases.

## [62:29 – 66:53] HTTP content negotiation

**Definition:** *"a mechanism using which client and server agree on the best format to exchange data. The client can indicate its preferred format... and the server will try to respond with a compatible format, or if not available, a fallback format."* Three types:

- **Media type negotiation** — client specifies the desired format via the `Accept` header (`application/json`, `application/xml`, etc.).
- **Language negotiation** — client requests content in a specific language via `Accept-Language` (English, Spanish, etc.).
- **Encoding negotiation** — client specifies supported compression via `Accept-Encoding` (gzip, deflate, etc.), and the server responds compressed accordingly.

The "Content Negotiation Demo" app exposes three dropdowns: Select Language, Select Format, Select Encoding.

- **Default (English + JSON):** request sends `Accept-Language`, `Accept: application/json`, `Accept-Encoding: gzip, deflate, br, zstd`; response body is `{"message":"Hello, world!","description":"This is a demo of content negotiation."}`.

![Content negotiation demo, default English/JSON case, with the Accept/Accept-Language/Accept-Encoding request headers and English JSON response](images/21_content_negotiation_default.jpg)
*[65:15] Default request/response — English, JSON, gzip; response body `{"message":"Hello, world!","description":"This is a demo of content negotiation."}`.*

- Switching **language to Spanish** returns the same JSON shape but in Spanish: `{"message":"Hola, mundo!","descripcion":"Esta es una demostración de negociación de contenido."}`.
- Switching **format to XML** (Spanish still selected) returns `Content-Type: application/xml` and body `<response><message>Hola, mundo!</message><description>Esta es una demostración de negociación de contenido.</description></response>`.

![Content negotiation demo with Spanish + XML selected, showing the XML response body](images/22_content_negotiation_xml_spanish.jpg)
*[66:15] Format switched to XML, language Spanish: `Accept: application/xml`, `Accept-Language: es`; response `Content-Type: application/xml; charset=utf-8`, body `<response><message>Hola, mundo!</message><description>Esta es una demostración de negociación de contenido.</description></response>`.*

*"On a high level, these are the benefits of using content-negotiation-based headers: the client can let the server know its preferences, whether it's the data format or the language of the data, and depending on that the server can decide to send according to that format — it can make the life of the client easier by sticking to the preferences."*

## [66:53 – 68:51] HTTP compression

Still under the content-negotiation umbrella. The server-side JSON response is swapped for a **very large file of ~11,000 entries** to demonstrate compression:

- With gzip compression enabled: response `Content-Encoding: gzip`, transferred size **3.8 MB** (`Content-Length` ≈ 3,802,821 bytes) — negotiated because the client's `Accept-Encoding` lists gzip.
- With compression **disabled** server-side, the same 11,000-entry file transfers at **26 MB / 26.1 MB** — *"that's a huge increase in size."*

![Chrome DevTools Network panel showing two identical requests to /api/resource: one at 3.8 MB (gzip), one at 26.1 MB (uncompressed)](images/23_compression_demo.jpg)
*[68:21] Network panel, two runs of the same request: 3.8 MB with `Content-Encoding: gzip` vs. 26.1 MB with compression disabled (circled) — Burp Suite panel shows the raw gzip-compressed bytes and `Content-Length: 3802821` for the compressed run.*

Rationale: *"imagine every client having to download that file — it causes a lot of [waste] of bandwidth, and that is why we need compression, so that if the response size is very large we can compress it... and on the client side the browser can decompress it and it will get the same response."*

## [68:51 – 71:04] Persistent connections and keep-alive

- In **HTTP/1.0**, each request/response cycle required a separate connection — *"this created inefficiencies since establishing and closing TCP connections is resource intensive and slow."*
- **HTTP/1.1** introduced **persistent connections**: a single TCP connection can be reused for multiple requests and responses, avoiding the overhead of repeatedly opening/closing connections.
- The **`keep-alive`** mechanism/header is what enables this: it lets client and server reuse the same connection for multiple request/response cycles "until one of them decides to close it."
- Key points called out:
  - In HTTP/1.1, **connections are persistent by default** — nothing needs to be done explicitly; they stay open unless explicitly closed.
  - The `Connection: keep-alive` header is still sometimes used explicitly, and can carry options like a **timeout** (how long to stay open) or a **max** (how many requests before closing).
  - `Connection: close` closes the connection right after the response — the default behavior in HTTP/1.0, and something that can still be explicitly enforced in HTTP/1.1.
- *"That is some amount of information you just have to understand, but you usually won't be working with them — the default values work fine."* (No demo or diagram beyond the title card for this chapter.)

## [71:04 – 75:18] Multipart data and chunked transfer

Topic: how servers handle large requests/responses — files, video, image, audio — compared to a typical small JSON payload, using the "Handling Large Requests/Responses Demo" app.

**1. Multipart request (file upload).** Multipart is used for sending large or binary files; the key difference from a normal JSON body is that the file's binary data is transferred **in parts**. Demo: uploading `Zenitsu-dark.png`. The request carries `Content-Type: multipart/form-data; boundary=----WebKitFormBoundarycn7JAzmAvSCc5fPB` — the **boundary** is the delimiter marking where each part of the binary payload starts and ends: *"since our binary data... is transferred in parts, we want to specify what is going to be the delimiter — some kind of code that will separate the parts."* Searching the raw request for the boundary string shows it occurring once at the start of the binary data and again at the end. Response: `{"message":"File uploaded successfully","fileDetails":{"fieldname":"file","originalname":"Zenitsu-dark.png","encoding":"7bit","mimetype":"image/png","destination":"uploads/","filename":"33b1d301655cb848016f3726fdde6c4f","path":"uploads/33b1d301655cb848016f3726fdde6c4f","size":911908}}`.

![Multipart file upload request showing Content-Type: multipart/form-data with the boundary highlighted, and the JSON response with fileDetails](images/24_multipart_demo.jpg)
*[72:35] `POST /api/upload`, `Content-Type: multipart/form-data; boundary=----WebKitFormBoundarycn7JAzmAvSCc5fPB` (boundary string highlighted, search box shows it occurring 3 times in the raw request); response `fileDetails` for `Zenitsu-dark.png` (`image/png`, 911,908 bytes).*

**2. Streaming responses (chunked transfer).** Goal: stream a large text file from server to client in chunks instead of one large response. Request: `GET /api/stream-data`, `Accept: text/event-stream`. Response headers: `Content-Type: text/event-stream` (data streams via events), `Connection: keep-alive` (stays open until all data is sent), `Content-Length: 6489478`. Body streamed: the text of **"The Project Gutenberg EBook of The Adventures of Sherlock Holmes"** by Sir Arthur Conan Doyle, used as a large public-domain sample payload. *"The client keeps appending all the data that it is receiving from the server and constructing this whole text file"* until the transfer completes.

![Streaming response demo: repeated GET /api/stream-data requests in Burp history, response headers Content-Type: text/event-stream and Connection: keep-alive, with the streamed Sherlock Holmes text visible on the frontend](images/25_streaming_demo.jpg)
*[74:19] `GET /api/stream-data` (`Accept: text/event-stream`) → `Content-Type: text/event-stream`, `Connection: keep-alive`, `Content-Length: 6489478`; body is the streamed text of The Project Gutenberg EBook of The Adventures of Sherlock Holmes; frontend panel shows the accumulating text and repeated stream requests in the Burp history.*

## [75:18 – 78:13] SSL, TLS and HTTPS

- **SSL** was the original protocol for securing client↔server communication, encrypting sensitive data (passwords, credit card numbers) so it can't be intercepted by attackers. It is **now outdated** due to security vulnerabilities and has been **replaced by TLS**.
- **TLS** is the modern, more secure version of SSL: it encrypts data in transit, protecting it from interception and tampering. It works by using **certificates to authenticate the server** and establish an encrypted connection, preventing eavesdropping and data breaches. TLS is continuously updated with newer versions offering better security — *"the current recommended version is TLS 1."* (the sentence is cut off in the captions, but this refers to TLS 1.3, the modern recommended version).
- **HTTPS** is *"basically HTTP but with more security features, which are provided by SSL or TLS — initially it was SSL and now it is TLS."* Visiting a site over HTTPS means TLS encrypts the communication between browser and server, protecting sensitive data like login credentials from interception.

![SSL, HTTPS, TLS labels drawn on the canvas with a connecting arrow](images/26_ssl_tls_https.jpg)
*[75:57] "SSL", "HTTPS", "TLS" — the three terms and how they relate (SSL → superseded by TLS; HTTPS = HTTP secured via SSL/TLS).*

## Closing

*"We talked about a lot of stuff, I hope you're able to digest that, and I hope you rewatch some of the sections so that you are able to internalize all of them."* The presenter frames this as a sufficient foundation for backend work: *"if you understand this much, if you internalize this much, and you can visualize the whole flow of all the components that we talked about today, then you're good to go — you'll be able to understand all you need to understand, and you'll be able to debug most of the stuff."* He notes there's more to read on HTTP, TLS, or TCP if desired, but this covers what's needed to work on backend systems.

---

## Key takeaways

- HTTP rests on two pillars: **statelessness** (no memory between requests, so every request is self-contained) and the **client-server model** (client always initiates; server always responds).
- **Headers** exist as an out-of-band metadata channel (the parcel-label analogy) and fall into four categories: **Request**, **General**, **Representation**, and **Security** headers — extensible and usable as a "remote control" for negotiating behavior between client and server.
- **HTTP methods** encode *intent*: GET reads, POST creates, PATCH partially updates, PUT fully replaces, DELETE removes. GET/PUT/DELETE are **idempotent**; POST is **not**.
- **CORS** has two flows: a **simple request** (browser just checks for `Access-Control-Allow-Origin` on the response) and a **preflighted request** (browser sends an `OPTIONS` request first whenever the method isn't GET/POST/HEAD, non-simple headers are used, or the content type isn't one of the three "simple" types — which in practice means almost every JSON API).
- **Status codes** are a standardized, language-agnostic vocabulary: 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error — memorize at minimum 200/201/204, 301/302/304, 400/401/403/404/405/409/429, and 500/501/502/503/504.
- **HTTP caching** (via `Cache-Control`, `ETag`, `Last-Modified`, and conditional `If-None-Match`/`If-Modified-Since` requests answered with `304 Not Modified`) is powerful but manually fragile in production — tools like React Query offer a more robust client-side alternative.
- **Content negotiation** (`Accept`, `Accept-Language`, `Accept-Encoding`) lets the same endpoint serve different formats, languages, and compression schemes to different clients; **compression** (gzip) can shrink a payload from tens of megabytes down to a few, at the cost of a small amount of CPU.
- **HTTP/1.1 keeps connections open by default** (persistent connections / keep-alive), avoiding the cost of a fresh TCP handshake per request.
- Large payloads are handled via **multipart/form-data** (uploads, delimited by a boundary string) on the way in, and **chunked / `text/event-stream` streaming** on the way out.
- **HTTPS = HTTP + TLS** (TLS having superseded the now-outdated SSL): certificates authenticate the server and the whole exchange is encrypted in transit.

---

*Method: transcript and chapters via `yt-dlp`; on-screen content mapped using YouTube storyboard sprite sheets; frames captured at native 1920×1080 by downloading the video stream (format 299, 1080p60) and extracting exact timestamps locally with PyAV — no browser required.*
