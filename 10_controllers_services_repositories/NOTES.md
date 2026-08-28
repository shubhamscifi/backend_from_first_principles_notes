# 10. What are controllers, services, repositories, middlewares and request context?

**Video:** [youtube.com/watch?v=hyc-7w3pee8](https://www.youtube.com/watch?v=hyc-7w3pee8)
**Channel:** Sriniously
**Playlist:** Backend from First Principles
**Duration:** 59:57
**Uploaded:** 2025-01-16 (views at capture time: 53,107)

**Description (as given by the uploader):**
> In this video we understand the request lifecycle inside a backend server with controllers/handlers, services, repositories, middlewares and request context.
>
> Join the Discord community: https://discord.gg/NXuybNcvVH
>
> #backend #nodejs #golang #softwareengineering
>
> Nerd out about the history of technologies here https://www.fascinatingtechhistory.xyz/

**Format:** A single-presenter, whiteboard/digital-canvas lecture (dark canvas, hand-drawn diagrams built up incrementally in colored ink, small talking-head webcam picture-in-picture in the top-left corner throughout — the presenter never occludes the diagram). No chapters were published on this video, so all section breaks below are inferred from the content itself. There is no audience Q&A segment in this video — it is a solo, continuous lecture.

**A note on scope:** the presenter states up front that this video merges three topics that were originally planned as three separate videos — handlers/services and repository pattern, middleware, and request context — because they are closely related and he did not want to repeat the same setup three times.

---

## 1. Introduction: three topics in one video [0:00–1:19]

The presenter opens by stating the plan for the video: "in this video we are going to cover three topics handl services and repository pattern middle a and request context" (ASR garble for "handlers" and "middleware" — see the transcript glossary). He explains that these were initially planned as three separate videos, but because "these three topics are so closely related with each other... it'll be easier to explain all three of them in the same context instead of repeating the same thing again and again in different different videos." He notes he has mentioned handlers/services/repositories in passing in other videos before but has "never officially covered this topic" until now.

![Intro topics](images/01_intro_topics.jpg)
*[0:18] Title card: three red-circled bullet points reading "Handlers, services and repositories," plus "Middlewares" (green) and "Request context" (blue), listing the three topics the video will cover.*

---

## 2. Client, server, and the request lifecycle: entry point and routing [1:19–4:32]

The presenter starts the running diagram with a **client** and a **server**, communicating "over HTTP." He recaps that a request lifecycle has two halves: the part **external** to the server (sending the request, sending the response back — covered in an earlier video) and the part **internal** to the server, which is this video's focus: "what happens inside the server throughout the life cycle of the request."

He walks through the first two stages of that internal lifecycle:

- **Entry point**: "the moment our operating system forwards that particular h P request to the particular port... it can be 3,000 it can be 4,000 any port that your server is running your operating system forwards that request to your server and the request reaches your server that is the entry point of your request" (ASR garbles "HTTP" as "h P"). The server must be "doing some kind of listen on some particular port," which is how it receives the request.
- **Routing**: after the entry point, the request goes through "routing mechanisms." He gives example routes: `/users`, and a dynamic route example the ASR renders as "users sl12 three" — i.e. "users slash 1 2 3," or `/users/123`. Depending on "the routing algorithm," the request is mapped to "a particular Handler" — defined as "any function that we have predefined that is supposed to handle the request of that API."

He then poses the framing question for the whole video — having just named the three components as "handlers or controllers, services and repositories" — "why do we have three separate components, why don't we only have a single Handler which does all the stuff." His answer: **there is no hard requirement** to separate these responsibilities — "there is no uh requirement that we have to separate out the responsibilities into three different components, there is no hard requirement, it is just a design pattern so that your code base is scalable, it is more maintainable, and it is easier to add features and it is easier to debug things."

![Entry point, routing, and the Handler concept](images/02_entry_routing_handler.jpg)
*[4:32] Diagram: "Entry" (circled) → arrow → "/users" and "/users/123" routes → arrow to a circled "Handler" node, labeled below as "Handler/Controller."*

---

## 3. Handlers/controllers: the request and response objects [4:32–6:57]

The presenter names the first of the three components: the **Handler**, also called the **Controller** — "Handler SL controller" in the ASR (i.e. "Handler slash controller"), written on the board as "Handler/Controller." He states this pattern holds "in pretty much all the servers... does not matter you're dealing with goang or nodejs or python those are the three languages that I have personally used" (ASR garble for "Golang"/Go) — he adds that he is "not aware how the pattern works in other language" but is "pretty sure is is an established pattern" (a verbal stutter in the original).

Key claim: **in each Handler you receive at least two objects** (or "two variables," depending on the language) — a **request object** and a **response object**. The Handler "can take out values from that HTTP request from the request object, and it can send responses and it can modify response headers etc. etc. using the response object." Crucially, the developer does not construct these two objects themselves — "the runtime, the programming language that you are using" supplies them by default: "if you're using go then go provides these two objects to you... on your handlers parameters," and similarly in Node.js, "if you're using Express or anything like that you will get this request and response provided to you."

He then asks: what is the *first* thing a Handler needs to do? Answer: figure out what the request is about. Because routing has already mapped the request to this specific handler, "so we know that what particular API that this client is trying to call, we already have that part of the information." From there, the handler needs to "take out different different values so that we can process the request and send a response accordingly" — this can involve database operations, "external Logics," external API calls, sending emails, sending notifications, etc. Whether a response body is sent at all depends on the request type — he gives the specific example of a **DELETE** request: "restful standards say that you have to send a response code of 204 no content... with an empty response body."

![Handler/Controller with request and response objects](images/03_handler_controller_reqres.jpg)
*[6:57] Same diagram, extended: below "Handler/Controller" the presenter has added "request, response" with two downward arrows, marking that the handler receives these two objects.*

---

## 4. Extracting request data by HTTP method, and why we deserialize it [6:57–9:27]

The first concrete responsibility of the Handler/Controller: "you have to take out the data from this request object — that is the first responsibility of a Handler / of a controller." What exactly gets extracted depends on the HTTP verb:

- **GET** → take out the **query params**
- **POST** → take out the **request body**
- **DELETE** → (also) take out the request body
- **PUT / PATCH** → take out the request body

He is explicit that none of this is a hard requirement — "you can do everything in your Handler SL controller" (i.e. "Handler slash controller") — but "in a typical backend architecture this is how how we structure it to make it more skillable" (ASR garble for "scalable").

The presenter then connects this back to a previous video's material on serialization/deserialization, explaining *why* the next step (binding) is needed at all: "we are trying to trace the flow of the request from top to bottom... we are following the request from the top until it reaches our repository or our database layer." Because the client's request travels over the internet, it arrives **serialized as JSON** — "Json is a serializable format that is used across front end and backend boundaries," and while other serialization formats exist, "Json is the most popular one as of now." The controller layer's first job (language-dependent) is therefore to **deserialize the JSON into the language's native data format** — a per-language breakdown of exactly how follows in the next section.

![HTTP method → data source mapping](images/04_http_methods_data_source.jpg)
*[9:27] List, drawn under "request, response": "GET – query params," "POST – body," "DELETE – body," "PUT / Patch" (the board doesn't repeat "– body" for this last line, though the presenter says verbally that PUT/PATCH also read the request body), summarizing which part of the request each verb's handler must read from. (The presenter finishes this part of the diagram slightly after he has already moved on, verbally, to explaining why JSON deserialization is needed — the board catches up to the narration a beat later throughout this lecture.)*

---

## 5. Binding: deserialization and the 400 Bad Request [9:27–11:51]

Concretely, this deserialization is language-dependent:
- **Go** → deserialize into a native **struct**
- **Python** → deserialize into a **dictionary** or a **class**
- **Rust** → deserialize into a **struct**
- **Node.js** → often *not* done explicitly in the handler at all, because "there will be a middleware somewhere somewhere upstream before the routing happens which derealize all the Json into JavaScript objects" (ASR garble for "deserialize"); he names the common example: **"Json do body parer ET ET middle in our node J apps"** — i.e. the familiar JSON body-parser middleware in Node.js apps.

This whole step — "it deserializes into the native format of the programming language that you are using" — is commonly called **binding**: "this is also called binding, depending on what framework that you are using, but most of the frameworks use this terminology." If deserialization fails or any error occurs at this step, the server responds with **HTTP 400 Bad Request** and terminates the request immediately: "we don't continue, we don't proceed ahead."

![Binding: JSON → native format, and the 400 Bad Request](images/05_binding_400.jpg)
*[11:51] Diagram: "Hdlr" → "JSON" → "struct / dict / str" (abbreviations for the three per-language native formats named verbally: Go struct, Python dict/class, Rust struct) labeled "① binding," with an arrow down to "400 – Bad request" (the failure path). A "②" has begun to appear below, marking the next numbered step.*

---

## 6. Validation: checking the data [11:51–14:20]

Step two (again explicitly framed as describing "an ideal production grid backend pattern" — almost certainly ASR garble for "production-grade" — not a hard requirement): **validation**. The presenter refers back to a dedicated earlier video on validation and transformation, and restates the core advice: "you should validate everything that is coming inside your server from an external client — everything starting from your path parameters to your request body to your... query parameters etc. etc. — everything that you can validate, and be as specific as possible while you're validating it."

Why is this needed even after binding/deserialization? Because deserialization only gets the data into a language-native shape (a Go struct, a Python dict/class, etc.) — it does not confirm the data is *correct*. Validation checks that "all the data that the client has sent... is in the expected format, all the mandatory values are sent, all the values that are sent are in the expected format, there is no malicious intent, there is no... missing values etc. etc."

He adds one more reason binding/deserialization is more of a burden in some languages than others: "not every programming language" has equally good JSON support — "JavaScript has a very good support for Json because Json is inspired by the JavaScript object and it has first support for Json" (almost certainly meaning "first-class" support), "but then you come to other programming languages you don't have as... smooth integration with Json, we have to do a lot of manual processing." This is why the binding step is explicit, manual work in Go/Python/Rust but often invisible (handled by middleware) in Node.js.

![Controller → Struct → 400; ② Validate → Transform](images/06_validate_transform_intro.jpg)
*[14:20] Diagram extended: "Ctrlr: Struct" (short for "Controller") → "400 – Bad request" (repeating the binding-failure path at the controller level) plus "② = Validate ↓ Transform" — marking that validation is followed by an optional transformation step.*

---

## 7. Transformation: defaults and the sort-parameter example [14:20–18:40]

After validation, an **optional transformation** step: "after we validate the data that has come from the client we do some kind of modifications to make it convenient for our server to process the data." The presenter's worked example:

- A **GET** API that fetches all books, accepting an optional query parameter **`sort`**, whose value can be **`name`** or **`date`** (the book's created date).
- He states a general API-design principle he says will be covered fully in a dedicated upcoming video: **"query parameters you should try your best to do all the query parameters optional"** — establishing this early as "a good pattern."
- Worked scenario: the client calls `GET /books` with **no query parameters at all**. Validation passes (because `sort` is optional, there's no 400 error). Then, in the **transformation pipeline**, the server **sets a default**: if no `sort` value was passed, set it to (in his example) `date` — "or depending on the requirements you can also set it to name."
- Why bother with a transformation step instead of leaving the default-handling to later code? "So that we can make it more intuitive and more convenient for our downstream layers to process the data in a more expected way." Without it, "the service layer has to check if the S field is passed or not... then we have a condition branch there" (he says "S" for "sort" here) for every downstream consumer — "a lot of inconvenience." Doing it once, early, in a transformation pipeline "makes your code a lot more readable... makes your code follow an expected path of processing."

At the end of this section the controller has "a solid data format that is ready to get processed by your downstream layers," and the narrative moves to: **the controller layer calls the service layer**, passing it the validated/transformed data plus any other context the service might need — his example: **authentication information like user ID, user permissions, etc.**

![Validation/transformation with the sort example, and the hand-off to the service layer](images/07_validation_sort_example.jpg)
*[18:40] Diagram: "② Validate ↓ Transform, default → Sort = date" next to "/books?sort=..., GET, = name / dt" (shorthand for the `sort=name` / `sort=date` options); below, a cloud-shaped "data" bubble with an arrow to "③ Controller → Service," marking the transition into the next responsibility.*

---

## 8. The service and repository layers [18:40–24:47]

### The service layer

The presenter is emphatic about isolating the service layer from anything HTTP-related: "the service layer ideally should not deal with any kind of HTTP related stuff — we try to limit all the HTTP related stuff in the controller layer." His test for whether a service method is well-designed: **"if you take a look at your service method then from one look you should not not be able to tell that this is a function that is being used in an API"** (a doubled "not" in the original — the sense is that you should *not* be able to tell). A service method should be "in isolated manner," "take some data, process it, and return... data" without worrying about response codes, what kind of data it's receiving, validation, etc. — "that is the responsibility of the Handler layer, that's where we draw the... responsibility line."

Two shapes of service methods are described:
1. A service that does its own logic without touching the database — his example: **a service that only sends an email**, taking an email address as input, executing the send, and returning something like `{ success: true }` back to the handler.
2. A service that needs to **persist or fetch data**, in which case it "uses the repository layer for that kind of information."

### The repository layer

The **repository** (also called the **database layer**, "depending on what terminology that you and your team is using") — "the r again takes the data, whatever data that needs to be inserted or whatever data that needs to be fetched" (the presenter's shorthand "the r" here means "the repository"). His stated design rule, in full: **"the sole responsibility of repository layer is it takes whatever the data that has to be inserted or it takes all the filtering data, the sorting data, whatever data that is needed to fetch dat from database, takes all the data, it constructs the database query, and it returns whatever the result that was return return by the database, it has a single responsibility."** (The doubled "return return" is a stutter in the original audio.)

He gives a concrete anti-pattern to avoid: **"one repository method should only return one kind of data."** If you have "two repository methods, one for getting all books and one for getting a single book," you should **not** pass an optional parameter to a single method and branch on it to decide whether to return one book or all books — "you should not do that." Instead, each method should have exactly one job: a get-all method returns all books; a get-one method "needs to take the idea of that book and it needs to return the single book" (the ASR renders "the ID" as "the idea").

### Orchestration (back to the service layer)

The service layer, in turn, "also has the responsibility to orchestrate" — it can call **multiple** repository methods, merge their results, "take the necessary fields for different different results," and return the combined data to the handler. "A service layer can do a lot of things inside this a one service method, but a repository method should do a single thing" (fetch, insert, or delete, depending on the requirement). The service layer can also do things beyond the database entirely: "external API calling," sending notifications, "it sends like an email to your user," etc. His summary line: **"it does everything that an API needs to do, all the actual processing of the API happens in the service layer, handlers deal with data formats, the input data formats, the output data formats, the actual processing happens in the service layer, all the database calls happens in the repository layer, that's how we isolate the three layers."**

He then walks the example back up the stack: the service layer calls the repository to fetch all books (using the `sort` parameter from upstream), gets the result back, and returns it to the controller — "and now we are back at the controller layer."

![Controller → Service → Repository, with the orchestration and single-responsibility rules](images/08_controller_service_repo_orchestrate.jpg)
*[23:17] Diagram: "③ Controller → Service" / "HTTP" label / "Service" box with "data / email →" and "{success: true}" underneath / "Orchestrat" (short for "Orchestrate") labeled next to Service / "Repository → data" below, with "Sent →" and a date-format squiggle to the side — the full three-layer call chain with the orchestration and single-response-per-repository-method rules annotated.*

---

## 9. Back to the controller: deciding the response code [24:47–26:47]

The presenter recaps the four things the controller layer does, in order, drawing a numbered list:
1. **Bind** the data from the request.
2. **Valid[ate] & trans[form]** the data.
3. **Call service[]** — invoke the service layer, which does the actual processing (using the repository as needed).
4. **Send response[]** — once data comes back from the service layer, "the controller layer actually controls the data flow from client to server, from server to client."

For step 4, the controller must pick an **appropriate response code** depending on success or failure of the service call: on success, "it can be 200 codes uh it can be 200 2011 204" — read as the 200, 201, and 204 status codes (the ASR renders "201" as "2011") — "depending on the success it can be any of the 200 series codes." On failure, "it can also be 400 if it is a class failure" — almost certainly meant as "client failure" (a client-side error, contrasted with the server-side case that follows), though the audio literally renders "class" — "it will be 400 if it is a server failure it can also be 500." The controller is responsible for both picking the response code and sending "an appropriate error message if it was an error or send an appropriate success message with the success data." For the running example (get all books), the final response is **an array of books with a 200 status code** — "it it will return all the books an array of books with a response code of 200" (a stutter in the original).

He closes the first half of the video: "that's how the request life cycle looks for a single API call, and that's how handlers slash controllers, services, and repositories integrate or cooperate with each other to process data from a client and send an appropriate response back."

![The four-step controller summary, with response codes](images/09_request_lifecycle_summary.jpg)
*[26:32] Numbered list: "① Bind," "② Valid & trans," "③ Call service," "④ Send respon → 2xx | 4xx | 5xx" (all abbreviated on the board), with a circled "200 = [ ]" (the presenter's own square-bracket array notation) below representing the successful array-of-books response.*

---

## 10. Introducing middleware: boundaries in the request lifecycle [26:47–30:13]

The presenter redraws the request lifecycle: "let's do the whole request life cycle again but this time we'll use middle ver and we'll understand how middle W work and where do they actually come in" (ASR garble for "middleware(s)"). He frames middlewares as sitting at **boundaries between functions**: from the moment the request hits the entry point, there can be "different different functions in between" — he explicitly calls these "break points," "boundaries of different different functions" — potentially one before routing, one or more after routing, before the handler/service/repository stack executes, and again afterward, "until the response is sent back to the client."

He recaps what's already been covered (routing; the handler → service → repository → response chain) and then names the new pieces: **"we call these functions middle ver and from the name you can take some meaning out of it that these functions are supposed to be executed somewhere in the middle"** — "somewhere in the middle of what, in the middle of these things, in the middle of routing, in the middle of Handler services and repositories, and in the middle of sending the response back to the client" — "these functions are executed in the middle boundaries of different different execution environments or different different exec context, that's why they are called middlewares."

![The request lifecycle re-drawn with middleware function boundaries](images/10_middleware_boundaries_intro.jpg)
*[28:19] Diagram: a horizontal chain of boxes labeled "fnc," "fnc," "Routing" (with "/users" and "/uri/123" beneath it), "fnc," "fnc," "Hand / Con / Rp" (shorthand for Handler / Controller / Repository), "fnc" — visualizing middleware "fnc" boxes bracketing the routing stage and the handler/service/repository stage.*

---

## 11. Middleware anatomy (request, response, next) and why we use them [30:13–36:44]

### The three arguments

Like handlers, middlewares "also get a request these also get a response object" from the runtime by default — but with **one additional capability**: they also receive a third argument, **`next`** ("next is a function"), which lets execution cross from one middleware boundary to another: "to cross this boundary from one middleware to next middleware the runtime gives us one function called next, and as the name sounds we are just proceeding to the next... execution function." He notes `next` doesn't always lead to "the next middleware" specifically — "we cannot always say the next middleware because... this is going from one middleware to our routing, or... this going from one middleware to our handl" (cut off short for "handler") — so more precisely, **"next function passes the execution to the next context, whatever context next is supposed to process the request or is supposed to process the response"**.

Because middlewares receive the request and response objects, they can, just like handlers, **read values out of the request** and **send a response back to the client directly** — "from this point only, the request may not reach our routing part... may not reach... the handlers, which is far ahead in the request life cycle." This means a middleware can short-circuit the whole pipeline before it gets anywhere near business logic.

### Middlewares are optional, and order matters

He stresses: **"middlewares are optional functions"** — depending on requirements, a request can skip straight from routing to the handler with zero middlewares in between; "all the middlewares are optional, that's something you have to keep in mind."

### Why use middleware instead of inline code?

His analogy: the same reason we use functions at all — "so that we don't have to write the same set of lines... in different different places." A backend application "receives thousands or... millions and billions of requests every day," has to do "some kind of security operations, logging operations, and authentication operations, and data passing operations" for *all* of them, and typically has "hundreds and sometimes thousands of API endpoints," each needing its own handler. Without middleware, you'd have to duplicate the same operations in every single handler — and even wrapping the duplicated logic in a plain function still means remembering to call that function in every handler. **Middleware removes even that last bit of duplication** by delegating common concerns (security, logging, data passing, compression, etc.) to a separate stage of the request lifecycle that runs automatically for every request headed toward the handler.

### Ordering is important

Because each middleware uses `next` to hand execution to the following stage — middleware → middleware → routing → middleware → handler/service/repository → middleware → response — **the order in which middlewares are wired up determines the order in which this handoff happens**, and that order is a deliberate design decision, not an accident.

![The complete middleware pipeline: req/res (handlers) vs. req/res/next (middlewares)](images/11_middleware_req_res_next.jpg)
*[32:22] The same fnc-chain diagram from the previous image, now with the underlying primitives labeled: a curly brace under the handler/service/repository block reading "req, res" (circled), and a curly brace under the middleware "fnc" boxes reading "req, res, next" — contrasting what a plain handler receives with what a middleware receives.*

---

## 12. Middleware examples: security, logging, error handling, compression, data parsing [36:44–51:00]

The presenter lists common categories of middleware, then works through each in turn, explaining *why* it's implemented as middleware rather than inline handler code. He first sketches an overview list (misheard/mis-transcribed as "materials" in the ASR — he means "middlewares"): **Security** (CORS, security headers, authentication, rate limiting), plus, in a second column, **logging and monitoring**, **global error handling**, **compression**, and **data parsing**.

![Overview list of common middleware types](images/12_middleware_examples_list.jpg)
*[39:29] Two-column list: left/pink — a circled "Middleware" header; right/green — "Security → CORS, Secur'n header, Authn, Rate limit" (the board abbreviates "Security header" and "Authentication") and, below, "Logging and monitoring," "Global error handling," "Compression," "Data parsing."*

### CORS (Cross-Origin Resource Sharing)

Referred to by the ASR as "course"/"course u," this is "a security mechanism, a privacy mechanism followed by the browsers, which states that your application that is running in the browser cannot access resources outside of your own origin" — e.g., a page on `example.com` can, by default, only access resources from `example.com`. To relax this, "if the resource — the remote resource — sends an appropriate header which says that your client is allowed to access the resources from this server, in that case the browser won't block the request." On the server side, the runtime automatically supplies the request's **origin** value; the middleware checks that origin against the set of allowed origins (e.g., the known frontend domain) and, if it matches, adds the appropriate CORS response headers before calling `next()`; if it doesn't match, no headers are added and "the browser will block the request by default." He notes the full CORS mechanism was already covered in the channel's HTTP video in the "Back end from First Principles" playlist and does not re-derive it here. Why is this a middleware? Because (1) it "needs to happen... for each API call that our server will receive" (reduces duplication), and (2) "it needs to deal with the request object or the response object" — "it takes the origin out of the request, it modifies the response headers" — exactly the shape of thing middleware is for.

### Security headers

Similarly implemented as middleware: the server "can set different different security headers for example content security policy etc. etc." for every API call — "it gets the request, it adds the appropriate security headers, and it forwards that to the next middleware."

### Authentication

Made a middleware "because we don't want to duplicate the function of getting the token." Typically, authentication middleware extracts a credential — "some kind of token can be JW it can be S ID" (the ASR's rendering of **JWT** and **session ID**) — from the request object, headers, or payload depending on the implementation, and verifies it. **On failure**, it immediately sends **HTTP 401 Unauthorized** back to the client and terminates the request "right there," without forwarding to the handler or the next middleware. **On success**, it extracts whatever is needed — e.g., **user ID**, **permission**, or **role** (admin or not, etc.) — and **adds this to the request context** (introduced properly later in the video) before calling `next()`. He references an earlier "authentication authorization video" in the playlist for background on RBAC (role-based access control — ASR: "RB").

### Rate limiting

Implemented so "one client cannot do a lot of request in a short amount of time." The developer decides a threshold and a time window themselves — his example: checking "whether this IP address has made more than 30 API calls in the last 2 seconds," and more generally deciding a threshold of "30 API calls" vs. "500 API calls," entirely up to the implementer. Rate limiting is typically checked **per IP address**. If the client exceeds the limit, the server responds with **HTTP 429** ("too many requests"); otherwise, execution passes to the next middleware via `next()`.

### Logging and monitoring

Every time an HTTP request comes in, this middleware logs information to the terminal or a log file for later debugging and reporting — e.g., "what is the path we are trying to access which is users," "what is the request method which is get," "what are the query parameters," "what is the request board" (ASR garble for "request body") — "we can log a lot of information for each request so that it's easier to deug and it's easier to audit" (ASR garble for "debug").

### Global error handling

Presented as something "you feel every backend application should some kind of should have some kind of global error handling" for (the grammar tangles slightly in the original audio; the sense is clear: every backend should have some kind of global error handling). No matter where an error occurs — handler layer, service layer, or any middleware along the chain — this middleware "can get that error... that generic error, whatever happened," and from it determine whether it was a **client error** or a **server error**, then respond with a properly structured **400** or **500** class error, typically carrying a message and/or a code/ID so the frontend can render user-friendly messages. Direct quote: **"the goal of the global error handling middleware is it takes out an unstructured error from anywhere from our app."**

**Why it must be the *last* middleware:** because errors can occur at any point in the pipeline, the error-handling middleware needs to be positioned after every other stage so it can catch whatever bubbled up. If it were placed somewhere in the middle instead, "if you use error middleware somewhere in the middle then if some error happens in our Handler at this point then the error middleware won't have access to that error because the execution of that middleware was happening here but our error occurred somewhere in the here and the request flows this way, it flows one way, we cannot get the error back here." This is his concrete illustration of why middleware **ordering** matters.

### Compression

For large responses ("a Json which has thousands and thousands of fields"), he says we "can use some kind of compression algorithm like G etc. etc." (almost certainly gesturing at gzip, though the audio only renders "G") "to compress that response and send the response back"; "typically modern browsers have the capability to decompress that response back to a format that browsers can understand, that clients can understand," so the wire transfer is compressed but the client-side representation (e.g., a JavaScript object) is decompressed transparently.

### Data parsing

The serialization/deserialization process (i.e., binding, discussed earlier as a controller responsibility) — "for data passing the process of serialization and deserialization we can also delegate that to a middleware, so that we don't have to do that in different different handlers" — he notes this depends on the team's conventions/standards, and that validation/transformation could likewise be delegated to a dedicated middleware instead of living in the controller.

### Recap: a typical middleware ordering

"That's the reason typically in our rec life cycle the first middleware that gets executed is course" — "course" being the ASR's rendering of "CORS" — "because if it is coming from an origin that is not supposed to have access to your server... you want to find out that information at the early stage of your request so that you can terminate the request right here." After that, "we usually execute some kind of logging middleware, then we have authentication, then at the end we have global error handling." He reiterates that the right order depends on the application's own requirements and should be deliberately thought through, not assumed.

![Final annotated middleware-types diagram](images/13_middleware_examples_annotated_final.jpg)
*[49:07] The same two-column list, now fully annotated in green: "Security → CORS, Security header, Authn" (circled), "Rate limit," with "401 → UUID / Role" and "429 --" written below (authentication's failure code and payload, and rate limiting's failure code); "Logging and monitoring → /users /GET → 4XX"; "Global error handling" (circled) → "5XX"; "Compression →" with a gzip-like squiggle; "Data parsing" — the complete picture of every middleware example discussed, with their associated status codes.*

---

## 13. Request context: definition and purpose [51:00–54:35]

Having used the authentication middleware's storage of user ID/role as a teaser, the presenter now names the concept properly: **request context**. He states this is a near-universal concept: **"every framework, every language, every library provides some kind of request context implementation"** (Node.js, Go, Python, etc.), whether as "an abstract concept" or "a concrete implementation" — the exact mechanism varies by language/environment, but "this concept kind of remains the same across different different languages."

**Definition** (his words, lightly cleaned of ASR repetition): request context is "some kind of storage or some kind of state that is scoped for a particular request... limited to a particular request." Every incoming request — and a server may receive "hundreds and thousands of requests" from "hundreds and thousands of clients" — gets its own such context, "depending on the implementation of your HTTP server."

**Why have it?** So there is "some kind of storage or some kind of state attached which is accessible across our middleware and handler boundary." Recall the earlier picture: a request passes through a chain of middlewares (CORS, logging, routing, authentication, application-specific permission checks, etc.), then the handler logic, then global error handling, before a response is sent. The context is typically **"some kind of storage, usually a key value pair"** — one middleware can set a value in the context, and a later middleware or the handler can read that same value **"without explicitly passing those values directly, without coupling the system together too closely."** His summary: it is "a shared state," modifiable and readable by all middlewares and handlers, that exists "for the sake of convenience" and to avoid tight coupling between stages that would otherwise need to pass data through explicit function parameters at every hop.

![Two kinds of cross-cutting reach: "Logs" vs. the request context](images/14_context_logs_vs_context_arc.jpg)
*[54:23] The middleware pipeline diagram redrawn with two colored arcs layered on top: a green arc labeled "Logs" spanning a subset of the function boxes, and a blue arc spanning the entire pipeline end-to-end — illustrating that logging touches specific stages, while the request context is reachable from every stage across the full lifecycle of one request.*

---

## 14. Request context in action: authentication data and the security rationale [54:35–58:02]

He walks back through the authentication example with the context concept now explicit. In the authentication middleware, credentials are verified — "the email and the password" on a login attempt (creating the user if this is the first login, or looking up the existing user otherwise) — and the middleware takes out the **user ID** and the **role** ("the role can be user or admin or sales, any role, right, depending on your RB implementation" — "RB" is his shorthand for RBAC, role-based access control, again pointing to the earlier authentication/authorization video). More generally, post-authentication data can include **permissions** — e.g., whether the user has **read** permission or **write** permission for a resource. All of this — "metadata about the request... only limited to this request" — is stored in the context.

**Worked example — inserting a book:** suppose the endpoint is `POST /books`. Upstream, the authentication middleware has already verified the user's token/credentials and saved the resulting user ID/role into the request context. When execution reaches the handler, the handler pulls the user ID out of the **context** — **not** out of the client-submitted request payload — and uses that as the `user_id` field when inserting the new book row. **Why not trust the client's own payload for this?** Because "a client with a malicious intent can send the user ID of some other user to do unexpected operations in our server." By always sourcing identity-sensitive fields from server-verified context (populated by authentication) rather than from client input, downstream code — handlers, later middlewares, "different different RB layers" — can safely check "whether the user has permission to insert a book or not, we can take that from this, if the user is an user, if the user is an admin" (a slightly loose phrasing in the original audio — "if the user is an user" — kept verbatim here).

He restates the core definition once more as a closing line: **"a context is just a shared state that is accessible to all the middlewares and handlers, so that our system is not closely coupled."**

![Request context worked example: authentication data flowing into a protected endpoint](images/15_request_context_example.jpg)
*[56:20] Diagram: what reads as "Strong Auth = UUID, Role → user / admin" (likely shorthand for "Storage: Authentication..."), with "userId," "usr/adl..." (permissions), "req/con..." grouped in an oval, and "/book" noted at the lower left — the authentication middleware's output (identity + role) being written into the context and later read by the `/books` handler.*

---

## 15. Other uses of request context: tracing and cancellation [58:02–59:57]

The presenter gives two further concrete uses of request context beyond authentication data:

1. **Request ID for tracing.** A middleware placed early ("somewhere upstream") generates a unique ID — a **UUID** ("uu ID") — and saves it into the context. From then on, throughout the rest of that request's execution, code can pull this same ID back out of the context to use for logging, and to attach to outgoing calls to other services — his example: in a **microservice architecture**, the ID can be sent as a header on downstream API calls, "in the header let's say x request ID or something like that" (i.e. an `X-Request-ID`-style header). The payoff: "when we are auditing our logs or when we are reviewing our logs, when we are debugging something, we can trace the request where it started from, which service it started from, all the services that it called, etc." — all made possible because "we have a shared state which is called request context where we can save information for that request."
2. **Cancellation, aborts, and deadlines.** Direct quote: **"request context we also use to send cancellation signals and abort signals and deadlines to our downstream external services, so that our service does not hang up perpetually."**

He closes the video here: "these are all the use cases of request contexts that we typically have in a backin server, so that's all about uh handlers, Services, repositories, middlewares, and request context" ("backin" is an ASR clip of "backend").

![Final, most-annotated view of the request context example](images/16_request_context_final.jpg)
*[58:20] The same "Strong Auth = UUID, Role → user/admin" diagram, now further circled/emphasized around the "userId / usr/adl.. / req/con.." grouping — the presenter's closing recap of everything a request context is holding for this one request (identity, role, permissions) before wrapping up.*

---

## Key takeaways

- A request's journey **inside** the server (as opposed to over the network) is the video's subject: entry point → routing → (middlewares) → handler/controller → service → repository → database, and back out.
- **Handler/Controller, Service, and Repository are not mandatory** — splitting responsibilities this way is a design pattern purely for scalability, maintainability, ease of adding features, and ease of debugging.
- **Controller responsibilities, in order:** (1) bind/deserialize the request into a native format (400 on failure), (2) validate the data, (3) optionally transform it (e.g., fill in defaults for optional query params), (4) call the service layer, (5) pick an appropriate response status code and send the response.
- **HTTP-verb-to-data-source mapping:** GET → query params; POST/PUT/PATCH/DELETE → request body (DELETE can also carry a body per the presenter, though a 204 No Content response with an empty body is the RESTful norm for DELETE responses).
- **Service layer rule of thumb:** it should be indistinguishable from a plain, HTTP-agnostic function — no status codes, no request/response objects, just data in, data out. It "orchestrates" one or more repository calls (and/or external calls, emails, notifications).
- **Repository layer rule of thumb:** single responsibility per method — one method returns one *kind* of result (e.g., don't overload a single method to sometimes return one record and sometimes a whole collection based on an optional parameter).
- **Response codes mentioned:** 200 / 201 / 204 (success family), 400 (bad request / client failure), 401 (unauthorized), 429 (too many requests), 500 (server failure).
- **Middlewares** sit at the boundaries between processing stages, receive `(request, response, next)`, and are entirely optional. `next()` hands execution to whatever the following stage is (another middleware, routing, or the handler).
- **Why middleware exists:** to avoid duplicating cross-cutting logic (security, logging, data parsing, compression, etc.) across every one of a backend's (potentially thousands of) handlers — and to avoid even the lesser duplication of manually calling a shared helper function from every handler.
- **Middleware order is a deliberate design decision** — canonical example: global error handling must run *last* because it can only see errors that occurred upstream of it, not downstream; a typical overall order is CORS → logging → authentication → ... → global error handling.
- **Middleware examples covered:** CORS, security headers, authentication (401 on failure; writes user ID/role into context on success), rate limiting (429 on breach; per-IP thresholds), logging/monitoring, global error handling (400/500 with structured messages), compression (e.g., gzip), data parsing (serialization/deserialization, sometimes delegated here instead of the controller).
- **Request context** is a near-universal, per-request shared state/storage (conceptually a key-value store) accessible to every middleware and handler in that request's lifecycle, used so stages don't need to pass data through explicit parameters (avoiding tight coupling).
- **Security rationale for context:** always source identity-sensitive fields (e.g., user ID for a write operation) from the *authenticated* context, never from the client-submitted payload — otherwise a malicious client can impersonate another user by simply supplying a different ID in the request body.
- **Other request-context use cases:** propagating a request ID (UUID) end-to-end for log tracing across microservices (e.g., via an `X-Request-ID` header), and carrying cancellation/abort signals and deadlines to downstream external service calls so a service doesn't hang indefinitely.
- Several topics are explicitly deferred to other videos in the "Backend from First Principles" playlist: the external (client↔server) request lifecycle and CORS mechanics (HTTP video), serialization/deserialization and validation/transformation (dedicated video), RBAC and authentication methods (authentication/authorization video), and full REST API design principles (an upcoming video referenced as "the next video").

---

*Method: transcript and metadata pulled via yt-dlp (auto captions + storyboard sprite sheets); this is a continuously-built whiteboard/digital-canvas lecture with no scene cuts or slide flips, so 16 frames were chosen at the points where the presenter's running diagram was most complete for a given sub-topic (verified against ±30–40s scan windows of the locally downloaded 1080p60 stream) and extracted at native 1920×1080 resolution with PyAV; no compositing/median-occlusion was needed since the small talking-head PiP never covers the diagram area.*
