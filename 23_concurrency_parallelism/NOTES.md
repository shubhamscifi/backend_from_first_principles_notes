# 22. Concurrency & Parallelism: IO Bound vs CPU Bound

[Watch on YouTube](https://www.youtube.com/watch?v=bs9MEYRTA30) — **Sriniously** — 88:05 — uploaded 2026-01-01

Part of the "Backend from First Principles" series (video 22 in the creator's own numbering). A single-presenter, whiteboard/code-editor lecture (no interviewees, no Q&A segment) building a mental model of how backend systems do "multiple things at once" — starting from OS threads, up through event loops, Go's goroutine runtime, async/await state machines, and the race conditions/locking that shared state introduces.

**A note on section timestamps:** the video's own YouTube chapter markers (visible in the description) drift substantially from where the discussed topics actually start for a large stretch of the video — in places by 7–10 minutes (e.g. the posted "Virtual Threads & Goroutines" chapter is marked at 50:28, but the goroutine discussion doesn't actually begin until ~60:26). The section boundaries below were rebuilt from the real topic-transition sentences in the transcript, not copied from the posted chapters, so they reflect where things actually happen in the video.

**ASR note:** the transcript is raw YouTube auto-captioning with no punctuation and several recurring mis-transcriptions, documented once at the top of `transcript.md` (e.g. "scheduleuler"/"shoulduler" → **scheduler**, "millconds"/"mconds" → **milliseconds**, "eol" → **epoll**, "KQ" → **kqueue**, "strct" → **struct**, "goin" → **goroutine**, "dialing" → **marshaling**). Quotes below are reproduced exactly as transcribed, including these quirks, rather than silently cleaned up.

---

## [0:00 – 2:51] Introduction: Why Concurrency Matters

Every backend system needs to handle multiple things at once. The presenter opens with the baseline failure mode: "Every backend system that you will ever build all of them will have one common requirement which is it needs to be able to handle multiple things at once" — because an HTTP web server that "can only process one request which is coming from a web browser" forces every other simultaneous user to wait or get an error that the server is busy. With even a modest thousand concurrent users, a one-request-at-a-time server "is a very impossible situation" that "will not work in a actual production application."

He frames the goal of the video as building a *mental model*, not a checklist of techniques: "This particular video has nothing... to do with any kind of technique or any kind of tips or any kind of concrete actionable items that you can just watch the video and go ahead and implement." Most engineers learn concurrency only as API surface — `async`/`await` keywords, threads — without understanding the underlying mechanics; the video's stated goal is to build a "clear mental model of how things work" starting "from ground up starting from the root level to handling or interacting with your application code."

<img src="images/01_title.jpg" width="800">

*[0:05] Title card, drawn live on an Excalidraw whiteboard: "Concurrency and parallelism."*

<img src="images/02_one_request_at_a_time.jpg" width="800">

*[1:49] Whiteboard sketch of a browser/client icon connected by an arrow to an oval labeled "HTTP," with "Express" written below alongside downward arrows — an early sketch of the client-to-backend request path referenced in the intro.*

---

## [2:51 – 9:44] The Cost of Not Using Concurrency

A concrete scenario: a single browser client sends a request through the backend's routing/service/handler/repository layers, which then queries a database and waits for the response. The wait time itself scales with deployment topology:

- Same machine / localhost: "on a local network while you are running your server in a local host this processing time might take somewhere around 1 to 2 millconds" (milliseconds).
- Same region, different availability zone (production): "this same query might take somewhere around 20 to 30 milliseconds."
- Different region entirely: "the same query might take somewhere around 90 to 100 millconds if it's a very far region."

The central question: while the server waits on that response, what is it doing? Under a naive synchronous, line-by-line server with no concurrency, the answer is nothing — "the CPU of our server is completely idle."

To quantify the waste, he notes "a modern CPU" executes "roughly speaking 3 billion instructions per second, which means 3 million instructions per millisecond." Sitting idle for 100ms therefore means the server "could have executed 300 million instructions... but instead since we are only processing one request at a time how many instructions it ended up processing ended up executing zero."

Scaling this to a realistic request: "a typical mid to complex level API call it will involve three to five database queries," plus calls to external services (email, Redis-style caching). Across roughly five total network operations at ~50ms average wait each, "in total it spent around 250 milliseconds waiting for network's response" — while actual CPU-side work (parsing, validating) "only used the CPU for 10 mconds." Net result: "your server's hardware resources CPU and memory they were idle 95% of the time" for that request. Generalizing across typical backend workloads, "more than 70% of the time in a typical backend application is spent on IO" (database, external API, or file-system waits) — and concurrency exists specifically to let the CPU do other useful work during that otherwise-wasted 70%+.

<img src="images/03_latency_scenarios.jpg" width="800">

*[5:10] Whiteboard listing the three round-trip-time scenarios — "1-2 ms," "20-30 m[s]," "90-100 m[s]" — bracketed together, next to the question "Server doing[?]" that this section poses.*

<img src="images/04_cpu_instructions_wasted.jpg" width="800">

*[6:38] Whiteboard math showing the "3 billion instructions/sec → 3 million/ms → 300 million instructions wasted during a 100ms idle wait" calculation.*

<img src="images/05_io_workload_breakdown.jpg" width="800">

*[7:28] Whiteboard tally of a typical API call's IO operations: "3-5 DB" queries, "1-2 email/redis" calls, a circled "5" next to "Network," plus "50%" and "250 ms" — the numbers behind the request's IO-wait budget.*

<img src="images/06_io_conclusion.jpg" width="800">

*[9:38] Whiteboard connecting the numbers to the fix: "95%" and "70%" written next to the IO sources ("DB," "Ext," "File") and "CPU"/network categories, with "Concurrency" circled as the answer to the waste just quantified.*

---

## [9:44 – 12:31] Concurrency vs. Parallelism: Definitions

With the motivation established, the video defines its two central terms:

- **Parallelism**: "we say that a program is parallel when it is able to execute multiple instructions at the same time at the same moment" — this requires hardware support, specifically "at least two cores of CPU to execute two different instructions at the same time," since a single CPU core can execute only one instruction at any given moment.
- **Concurrency**: achievable even with a single CPU core, because "concurrency is primarily about structuring our program" — writing a program so it can "start, pause, resume multiple instructions at any moment of time" so that it *feels* like multiple things are happening, even though only one instruction actually executes on the CPU at any instant.

The one-line summary given: "parallelism is about doing multiple things at once while concurrency is about dealing with multiple things at once."

<img src="images/07_concurrency_vs_parallelism.jpg" width="800">

*[11:28] Whiteboard diagram of the two concepts side by side: under "Parallelism," two separate circles labeled "1" each fed by their own arrow from a box marked "2 CPU" (two cores each independently executing one instruction at the same moment); under "Concurrency," a single up/down arrow next to "1 core" (one core switching between tasks over time).*

---

## [12:31 – 18:43] Visualizing Concurrent Request Handling

A worked timeline example on a single CPU core, with a millisecond ruler (0 through 60) and two simultaneously-arriving requests, A and B:

- Request A gets the CPU first and spends its first 5ms on "validation," "routing logic," and "JSON D serialization" (deserialization) — pure CPU work.
- At the 5ms mark, A issues a database query and no longer needs the CPU, so the scheduler switches the CPU over to B: "we used our CPU for the first 5 milliseconds and meanwhile request B was waiting."
- B then gets the CPU from the 5ms mark and uses it for about 15ms (until the 20ms mark) doing heavier work ("some kind of validation, some kind of a long recursion loop"), after which B also issues a database query and starts waiting.
- A's database responds at the 40ms mark, but A does not instantly regain the CPU — "there will be some kind of shoulduling logic or some kind of priority based logic" (scheduling) — A actually resumes at the 50ms mark, does its remaining CPU work (filtering values), and responds to the client. B's response and remaining processing follow the same pattern shortly after.

The key point drawn out: while A held the CPU, B got zero CPU access, and vice versa — yet across the whole timeline, "even though we had one core, we still did not waste any amount of CPU," because the CPU always switches to whichever task can currently make progress. Real servers juggle far more than two requests at once — logging to stdout is IO, "It is also trying to send telemetry data" (external API calls), and "it is also trying to run background jobs" — with CPU access divided across all of these competing demands.

From a client's point of view, both requests appear to be "currently processing" the whole time (that's concurrency), but "at this moment of time the moment you zoom in the moment you look at the time slice at one time window only one request is being processed by the CPU" — only true parallelism (two cores, each request getting its own core at the same instant) would let both actually execute simultaneously.

<img src="images/08_request_timeline.jpg" width="800">

*[17:47] The full millisecond-ruler whiteboard timeline for requests A and B: CPU-busy stretches (hatched bars) alternating with IO-wait stretches, with "waste" and "pregnant" (crossed out) annotations, plus a side note on logging/telemetry/background-job CPU competition.*

---

## [18:43 – 22:33] IO-Bound vs. CPU-Bound: The Real Definitions

Having built the intuition, the video now names the dichotomy explicitly: most of a request's lifecycle is *IO-bound* — waiting on external resources — while CPU is only actually used during real computation. Database interaction, file-system access, logging, and standard input/output are all IO-bound: "sending the request waiting for the response to come back." By contrast, validating a payload, walking JSON bytes, comparing and adding values, is CPU-bound work.

Because most backend applications are IO-bound, "for IO bound tasks one thing which is mandatory is concurrence" — otherwise, as already shown, ~95% of resources go to waste. Critically, the number of CPU cores doesn't change this: "The bottleneck is always going to be IO when we are dealing with backend applications."

Not all CPU-bound work is equal, however. Light CPU-bound work — validation, JSON marshaling — finishes in "one or 2 milliseconds" and is rarely noticeable. Heavy CPU-bound work is different: "image processing or graphics there are a lot of matrix multiplication and heavy computation tasks which use a lot of CPU cycles," and similarly, verifying a JWT in an auth middleware involves "encryption and very low-level computation" that "uses a lot of CPU cycles to process or to crunch numbers." For this heavy category, parallelism — not just concurrency — is what actually helps, since it uses multiple CPU cores to finish the work faster. Most backend systems need both: concurrency for the IO-bound majority (DB connections, external calls, file system, logging, background jobs) and parallelism for the CPU-bound minority — but that minority is small "unless you are doing some niche work of video encoding or encryption etc."

The section closes by naming the two fundamental mechanisms computers use to do multiple things at once — "fundamentally looking there are majorly only two ways. First is using threads and second event loops" — and asserts that every language-level concurrency primitive (Go's goroutines, JS/Node's async/await, Java's virtual threads) is ultimately built on top of one of these two.

<img src="images/09_why_io_cpu.jpg" width="800">

*[19:16] Whiteboard with "Why?" and "I/O" circled, and "CPU" / "Computation" written alongside — the presenter posing and then answering why the IO-bound/CPU-bound distinction matters.*

---

## [22:33 – 32:18] Threading Model Deep Dive

A thread is defined at the OS level, independent of any programming language: "thread can be considered as an independent piece of execution by your operating system." Creating a thread, the OS allocates two things:

1. **A stack** — tracks nested function calls (e.g. `main` calling `get users`) and local variables (e.g. `a = 3` inside `main`).
2. **An instruction pointer** — tracks exactly where execution currently is, so the OS can resume the thread correctly after a context switch.

A critical property: threads are governed by a **scheduler**, and for OS-native threads "this scheduleuler is controlled by our operating system" (a property that will later be contrasted with Go's own runtime scheduler). The scheduler assigns "each thread... a time slice for a particular amount of CPU processing," typically measured in milliseconds; after the slice expires, the scheduler pauses the thread, saves its state, and moves on to the next one. (The presenter recommends the book *Operating Systems: Three Easy Pieces* for anyone who wants to go deeper into OS scheduling algorithms — noting that's optional background, not required to follow the video.) This style of forcibly interrupting a thread's execution is called **preemptive scheduling**, "because threads or executions are preempted or stopped before they're finished whether they like it or not."

Blocking behavior: any IO or device operation (network calls, database calls — "database call is also kind of a network call" — logging) is one where "the CPU cannot do anything," i.e. the CPU is useless. When a thread hits such a blocking call, it tells the OS it's blocked; the OS "marks that particular thread... as blocked" and switches execution to a different thread. When the IO later completes (e.g. the database responds), the original thread becomes runnable again, but it doesn't instantly reclaim the CPU — it waits for the scheduler to pick it up.

Process vs. thread isolation is also covered: two separate *processes*, even running the same program, cannot see each other's memory (for security and memory-corruption reasons) — "the thread from process one is isolated from a thread from process two." But two *threads within the same process* **can** share memory — the heap, global variables, anything dynamically allocated. If thread 1 allocates a struct/object on the heap, "thread two can also access that particular object using a pointer" — with "no kind of copy no kind of serialization," which is why cross-thread access is fast. This shared-memory communication is powerful, but — as flagged here for later — dangerous. Finally, with genuinely multiple CPU cores (e.g. two), multiple threads can execute truly simultaneously in the same time window — that is parallelism, not concurrency.

<img src="images/10_scheduler_preemptive.jpg" width="800">

*[27:55] Whiteboard showing a "Scheduler" oval feeding three numbered boxes (threads 1/2/3) with a CPU time-slice figure in ms, plus "Blocking," a numbered list ("1 log," "2 network"), and "Preemptive scheduling" labeled at bottom right.*

<img src="images/11_thread_memory_sharing.jpg" width="800">

*[31:24] Whiteboard showing two thread boxes both connected to a shared "mem" circle, with "Memory," "The heap," "global variable," and "dynamically [allocated]" written below, and "Heap" / "pointer" circled next to a crossed-out "Copy Serial[ization]" — illustrating pointer-based, no-copy access to shared memory.*

---

## [32:18 – 37:11] Thread Overhead: Memory, Creation & Context-Switch Cost

Threads are powerful but expensive, and the video breaks the cost into three parts:

1. **Memory overhead.** Every new OS thread needs its own stack, and "this particular stack size on an operating system like Linux, it can be somewhere around 8 mgabytes" (megabytes) — mostly virtual memory (physical pages are only committed as needed), but still a real cost. Worked example: if a naive design spun up one thread per HTTP request and a traffic spike brought in 10,000 requests, even at a modest ~500KB–1MB actual usage per thread, that's "10,000 and more than around 8 or 9 GB of memory just to deal with HTTP requests" — before accounting for anything else the server needs memory for, risking an out-of-memory crash.
2. **Creation overhead.** Spinning up a thread requires a system call into the OS kernel, which sets up the stack, internal bookkeeping structures (like the instruction pointer), and registers the new thread with the scheduler. This takes "a few microconds to a few milliseconds" — small in human terms, but "a major overhead" and "a major cause of latency" at the scale of many function/request calls.
3. **Context-switch overhead** — described as "the last one which is the most important one and the major cause of latency most of the times." Switching from one thread to another requires saving the current thread's CPU registers, updating scheduler bookkeeping, selecting the next thread to run, then restoring its registers and state. This costs roughly "1 to 10 microconds in our modern hardware," depending on CPU cache locality — and "if we are talking about thousand threads then this context switch time can go beyond milliseconds and milliseconds of time." Crucially, "the context switch time is primarily very unproductive" — pure bookkeeping, not actual program work — which is why, in the presenter's words, "threads per request at least this kind of model has always struggled in terms of high concurrency... requirements" (the classic thread-per-request design).

<img src="images/12_creation_overhead.jpg" width="800">

*[~34:55] Whiteboard reading "(2) Creation: System call → OS kernel," with a circled list of what the kernel sets up ("stack," "data structure," "scheduler") and a millisecond-scale cost annotation.*

<img src="images/13_context_switch_overhead.jpg" width="800">

*[~36:30] Whiteboard listing the context-switch steps as numbered circles — (2) "book keeping," (3) "select," (4) "restore" — next to a "1-10 ms" per-switch cost figure and a "100" thread-count annotation.*

---

## [37:11 – 43:03] The Event Loop Model

The second mechanism for doing multiple things at once: "the second method that our operating system has to do multiple things at once... is the event loop model." Instead of many OS threads, "we usually have one thread," and that single thread relies on waiting plus callbacks rather than thread-per-task parallel bookkeeping. The one inviolable rule: "we can never block the event loop."

Mechanically: when a task (say request A) needs a database query, instead of blocking and waiting, it tells the event loop (via the language's async syntax) that it wants the result later, then "I am handing of [handing off] the control of CPU execution so that you can run other things" and is "pushed into a queue." The event loop keeps track of everything currently waiting on IO. To do this efficiently, it relies on OS-level readiness APIs — Linux's **epoll** (mis-transcribed as "eol"), and macOS/BSD's **kqueue** (mis-transcribed as "KQ") — which let a single loop "monitor all these thousand different connections at the same time in a loop." Each loop iteration follows the same cycle: "check for IO operation completion then run call back then back to the loop."

Because everything runs on one thread, there's no context-switching cost and no per-thread stack memory to allocate — which is why the event loop model is more efficient than threading specifically for IO-bound work: "for CPUbound operations, threading will always be faster than event loop" (and conversely, for IO-bound work, the event loop wins). The trade-off is strict: if a callback itself performs heavy CPU work (say 100ms+), "your event loop completely stops" — nothing else can run until that task finishes. In practice, typical backend/SaaS code rarely has CPU-bound tasks that heavy (exceptions called out: animations, image/video rendering, ML workloads), so this constraint is usually not the bottleneck in a typical backend. It's precisely because of this "never block the event loop" constraint that event-loop languages like JavaScript provide callbacks, promises, and async/await as convenience syntax — so developers don't accidentally write blocking code.

<img src="images/14_event_loop_model.jpg" width="800">

*[40:13] Diagram of the single-threaded event loop juggling three requests — "Request A waiting on DB query," "Request B waiting on HTTP call," "Request C ready to run" — cycling through "loop runs C's callback now," annotated with "never block event loop" and the OS primitives epoll and kqueue.*

<img src="images/15_block_event_loop_tradeoff.jpg" width="800">

*[41:52] Whiteboard with "Block" crossed out, an arrow to a circled "CPU" and a circled "100 ms," and a circled "Event loop" with an arrow back — illustrating that a 100ms CPU-bound task blocks the single event-loop thread until it finishes.*

---

## [43:03 – 50:54] Async/Await as Syntactic Sugar; Threading-Model Walkthrough

`await` is explained plainly: "the moment you write await whatever comes after that" is handed over to the event loop — execution gives up the CPU until the awaited operation (a DB call, an API call) completes, at which point the rest of the function resumes. All of these primitives — callbacks, promises, async/await — are "just a syntactic sugar" over the same underlying callback-and-queue mechanism.

The video then walks the same two-request (A, B) scenario through each concurrency model in turn, starting with the **threading model**. Request A arrives; its JSON body/query params are parsed (CPU work); then a database query is issued (e.g. `select star from users`). Under the hood this happens in phases: establish or reuse a (pooled) TCP connection, send the query as bytes, then call `read` on the database socket to wait for a response — "we have a socket using which we are communicating with our database," and that `read` call is exactly the blocking IO operation described earlier: "this is one of those function which is IObound." The moment the thread blocks on that read, the OS scheduler switches to another thread — meanwhile request B has arrived, and goes through the identical sequence: "the first thing that you do after receiving a request is we parse whatever the JSON body or whatever the query parameters," then its own query (e.g. `select star from orders`), also blocking on its own socket read. If a third thread is available it's used; otherwise everything just waits for one of the pending database responses. When a response arrives (network packets land), the OS scheduler wakes the corresponding thread, which deserializes the DB bytes into a native structure (object/array in JS, dict in Python, struct in Go), serializes the result to JSON, sends the HTTP response, and returns to the thread pool.

A Python pseudo-code example is shown: a `handle_request` function that runs `select star from users where id = ...`. Under a pure threading (non-async) model, the calling thread simply blocks at that database call and the OS switches to another thread behind the scenes — but to a human reading the source code, it "looks like" ordinary sequential, line-by-line execution; the thread switching is entirely invisible in the code itself.

<img src="images/16_threading_walkthrough.jpg" width="800">

*[45:22] Editor pseudocode trace headed "Threading" (with circled "A"/"B"): "Thread 1 (handling Request A): 1. Parse incoming HTTP request [RUNNING], 2. Call db.query(...) → sends bytes over TCP → calls read() on socket, which BLOCKS [BLOCKED]" / "OS Scheduler sees Thread 1 blocked, switches to Thread 2" — with Thread 2's identical steps below, then "OS wakes Thread 1: data arrived on its socket [RUNNABLE]... Thread 1 scheduled, continues: process query results, serialize HTTP response, send response, thread returns to pool."*

---

## [50:54 – 56:13] Event-Loop-Model Walkthrough

The same two-request scenario is now replayed under the event loop model, to highlight what actually differs: "there is not much of a difference" in the sequence of operations or the eventual result — "the difference lies in the pausing the blocking and the resuming of operations and how efficient it is."

Request A parses as before, then starts its database query — but instead of blocking, it registers a callback (conceptually `db.query(query, callback)`) and immediately yields back to the event loop; this "return" is not the HTTP response, just a handoff to run other work. Request B arrives while A is paused on IO, goes through the identical parse → query → register-callback → yield sequence. The event loop itself is described as a literal loop that, each iteration, checks whether any registered socket has become readable (via epoll/kqueue-style OS primitives) — when the database responds for request B first, the event loop notices "socket B is now readable," so it looks up and runs B's registered callback (do the remaining processing, serialize to JSON, send the response); when A's database response arrives afterward, its callback runs the same way.

The stated contrast with the threading model: the threading model resumes work using heavy OS-native constructs (instruction pointers, thread state); the event-loop model resumes work using lightweight callbacks instead.

<img src="images/17_eventloop_walkthrough.jpg" width="800">

*[52:21] Editor pseudocode headed "Single Thread running Event Loop": "1. Request A arrives → Parse HTTP request → Start async DB query (sends TCP, registers callback) → Returns immediately (NOT blocking!)," "2. Request B arrives (microseconds later)" with the same steps, "3. Event loop checks: any I/O ready? No. Loop waits on epoll," then "4. DB response for Request B arrives first → epoll returns, indicates socket B readable → Loop invokes Request B's callback," followed by the same for Request A — ending "One thread, but both requests handled efficiently."*

---

## [56:13 – 60:26] Callbacks vs. Async/Await in JavaScript (Code Comparison)

Two JavaScript code samples make the callback-vs-async/await contrast concrete. Pre-ES6 style: a database driver call takes the query as its first argument and a callback as a later argument — "this is what it looks like before ES6" — the callback receives an error in its first parameter and the result in its second, and the handler's logic (e.g. sending the response) lives inside that callback body. The problem is compositional: chaining a second dependent IO operation (another query, another API call) means nesting a second callback inside the first one's body, and "if you have let's say five or six of these async operations... for each of those you'll have to pass a call back," producing deeply nested "callback hell."

Post-ES6, the same logic is written "with modern JavaScript after ES6" using `async`/`await` — no explicit callbacks are visible ("there are no callbacks"), even though the presenter is explicit that this is "just a syntactic sugar" on top of the exact same callback mechanism: everything textually after an `await`, up to the function's end, is conceptually what gets passed as the callback. Chaining multiple sequential IO operations under `async`/`await` avoids the nested-callback pyramid entirely while doing the same underlying work. Underneath, it's still one thread — "no expensive stack memory allocating by your operating system," and the section restates the earlier IO-vs-CPU conclusion: the event loop wins for IO-bound work, threading wins for CPU-bound work.

<img src="images/18_callback_vs_asyncawait.jpg" width="800">

*[59:20] Editor frame headed "// Callback style (older)": `function handleRequest(request, sendResponse) { db.query("SELECT * FROM users WHERE id = ?", [request.userId], (err, user) => { sendResponse({name: user.name, email: user.email}); }); }`, followed by "// Async/await style (modern)": `async function handleRequest(request) { const user = await db.query(...); return {name: user.name, email: user.email}; }` — with "es6" circled below marking the dividing line.*

---

## [60:26 – 70:46] Virtual Threads & Goroutines (Go Runtime)

A third model, neither pure OS threading nor an event loop: "we call it virtual thread and not thread because" a real OS thread is managed natively by the operating system, which — as already established — is expensive to create, schedule, and context-switch. Go's own take on this is never actually called a "virtual thread" in Go's own documentation — "they call it a go routine" (goroutine). A Go program's entry point runs as a goroutine, and that goroutine can spawn further goroutines.

Go's standard HTTP server creates a new goroutine per incoming request — inside the standard library's `serve` function, which listens for connections and, per request, spawns a goroutine (using Go's `go` keyword) assigned to the registered handler. This is deliberate: because OS threads are so expensive (per the earlier memory/creation/context-switch breakdown), a thread-per-request design doesn't scale — but goroutines are cheap enough that Go's standard library can afford to create one per request without hesitation.

The Go runtime scheduler mechanics: a flag the presenter calls "go max" (GOMAXPROCS) controls how many OS threads Go creates — by default, one per available CPU core. With four cores, Go creates four OS threads ("these are those four threads m1 m2 m3 and m4"). Each OS thread has an associated queue of goroutines; the Go scheduler pushes each newly created goroutine into one of these queues, so a single OS thread ends up handling many goroutines over time. When a goroutine blocks on IO, the Go runtime scheduler — distinct from the OS scheduler — pauses it and hands that OS thread to another queued goroutine. Critically, switching between goroutines "is usually just a pointer switch, which means you just take the pointer and you point it to something else" — vastly cheaper than an OS-level context switch — which is why systems can run "thousands and millions of go routines" (memory permitting), roughly "100 times more go routines" than the equivalent number of OS threads for the same resource budget.

A Go handler code snippet is shown: a handler function runs `db.Query("SELECT * FROM users WHERE id = ...", userID)`; the instant this executes, the goroutine running that handler pauses, and the Go scheduler hands its OS thread over to a different goroutine (perhaps another request's handler, perhaps a logging task) — when the database eventually responds, the original goroutine resumes and sends the response. The core distinction restated: the goroutine model is conceptually similar to OS threading (blocking, pausing, resuming), but it adds an entirely separate scheduling layer — Go's own runtime scheduler operating on its own lightweight "virtual threads" — on top of, and distinct from, the OS's thread scheduler, which is what makes it so much cheaper than one-OS-thread-per-request.

<img src="images/19_go_scheduler_mn.jpg" width="800">

*[68:28] Editor whiteboard diagram of Go's M:N scheduler — OS threads M1–M4, each backed by a queue of goroutines (G1–G8, etc.), annotated "When G1 blocks on I/O, M1 picks up G2 from queue. No OS context switch. Just swapping pointers," plus "GOMAXPROCS" and "point[er]" callouts.*

<img src="images/20_go_handler_code.jpg" width="800">

*[69:48] Go handler code: `func handleRequest(request Request) Response { user := db.Query("SELECT * FROM users WHERE id = ?", request.UserID); return Response{Name: user.Name, Email: user.Email} }` — the DB call where the executing goroutine yields to the scheduler.*

---

## [70:46 – 76:15] How Async/Await Works Under the Hood: State Machines

Returning to JavaScript's `async`/`await`, the video explains the actual mechanism the language runtime uses. A concrete example function, `fetchUserData(userId)`, first awaits `db.getUser(userId)`, then awaits fetching that user's orders, then returns both. The core claim: "we can imagine an async function as a state machine" that interacts with the event loop.

Walking the equivalent transformed version: the function keeps a `state` variable (starting at zero — "in the first step our state is zero") plus variables to hold the eventual `users` and `orders` results. It defines an inner function — "we define this function which is called step and we return that after defining" — and that inner function runs "a switch statement" over the current state value, executing the logic for whichever state is active. In state 0, the state variable increments to 1, and the user-fetching database call runs; its `.then()`-style continuation assigns the result to `user` and advances the state further. Critically, between the point where a state's async work is kicked off and the point where its continuation actually runs, "our event loop is free is not executing this function" — it's free to run other, unrelated logic (other requests' handlers, etc.) — during exactly that gap. State 1 repeats the pattern for the orders query, and the final state returns `user` and `orders` together.

Two consequences follow directly from this state-machine model, both called out explicitly: first, "why can we only use await inside async functions" — because only a function declared `async` gets compiled into this state-machine form in the first place, so `await` has nowhere to attach outside one; second, "why blocking the event loop is so bad" — because a blocked event loop means the state machine can never advance from one state to the next, permanently stalling the function's progress. The presenter is explicit that internalizing this mechanism isn't required to use `async`/`await` correctly, but that it helps.

<img src="images/21_state_machine_code.jpg" width="800">

*[73:17] Code sample transforming `function fetchUserData(userId)` into its equivalent explicit state-machine form — a `state` variable, a `step()` function containing a `switch(state)`, and cases 0/1/2 each advancing the state after a `db.getUser`/`db.getOrders` call resolves — with hand-drawn arrows pointing at the `state`/`user, orders` declarations, the `step()` definition, and each `case` line, plus the state sequence "1 2 3" marked in the top-right corner.*

---

## [76:15 – 79:26] Race Conditions: The Lost-Update Problem

Concurrency's problems, the video argues, almost all trace back to one root cause: "shared state or shared memory." The illustrating example is a shared counter: two threads, A and B, both trying to increment the same `counter` variable (starting at 0) at essentially the same time.

Incrementing a variable actually takes three separate sub-operations: "first, it has to read the current value of the counter into a register" (a CPU register), then add one to that register's value, then finally write the register's value back to the counter variable. Walking an interleaved millisecond-by-millisecond timeline: at millisecond 1, thread A reads `counter = 0`; at millisecond 2, before A can increment its own register, thread B *also* reads `counter = 0`; at millisecond 3, A increments its register to 1; at millisecond 4, B increments its own register to 1; at millisecond 5, A writes its register value back, so "the value of counter variable is 1 at millisecond 5"; at millisecond 6, B writes its register value back too — also writing 1.

After two increments, the expected final value is 2; the actual final value is 1 — one thread's increment vanished entirely. "This problem is called a lost update problem," and more generally, "this is what we call as a race condition": two threads operating on one shared variable, with their read/modify/write steps interleaved in a way that silently discards one of the updates.

<img src="images/22_race_lost_update.jpg" width="800">

*[77:16] Editor frame headed "Race Condition: Lost Update" — "Memory: counter = 0"; a Time/Thread A/Thread B table (t1 A reads 0, t2 B reads 0, t3 A adds→register=1, t4 B adds→register=1, t5 A writes counter←1, t6 B writes counter←1); ending "Memory: counter = 1 (should be 2!)" and "One increment was completely lost."*

---

## [79:26 – 83:32] Race Conditions in Async/Await Code

A common assumption is directly challenged: "if I use a programming language like JavaScript which has a single thread and I use async" — surely race conditions can't happen? The video says this is wrong, using a bank-balance example.

Setup: a global `balance = 100`, and a `withdraw(amount)` function that checks `if (balance >= amount)`, and if true, calls `await processWithdrawal(amount)` (an async DB-backed operation), then afterward runs `balance = balance - amount`. `withdraw(100)` is called twice, effectively concurrently, in the same program.

Trace: the first call runs its check — "we compare the amount with the balance" — `100 >= 100` is true, so it enters the branch and hits `await processWithdrawal(100)`, yielding control back to the event loop *before* the balance is actually deducted. Because control was yielded, the second call now runs: its own check also finds `100 >= 100` true (the balance hasn't changed yet!), so it *also* enters the branch and *also* awaits, yielding again. The first call's awaited work finishes first, so it resumes and executes `balance = 100 - 100`, making "the balance is now zero." Only then does the second call resume from where it left off — but by this point balance is already 0 — so it executes `0 - 100`, leaving balance at −100, an invalid state that the initial check was specifically supposed to prevent.

The takeaway: "even if you use a single threaded async awaitbased setup you are still not free from race conditions," because an `await` yield point that sits between a check and a later mutation on shared state creates exactly the same kind of interleaving hazard as multi-threaded shared memory.

<img src="images/23_async_race_code.jpg" width="800">

*[80:16] JavaScript code sample: a global `balance = 100` and an `async function withdraw(amount)` that checks the balance, `await`s `processWithdrawal()`, then updates the balance — called twice back-to-back with `withdraw(100)`.*

<img src="images/24_async_race_trace.jpg" width="800">

*[81:16] Editor frame headed "Race Condition in Async Code," tracing `withdraw(100) #1` and `#2` side by side: both check `if (100 >= 100)` true; #1 awaits (yielded), #2's check also passes and it awaits (yielded); #1 resumes, `balance = 100 - 100`, "balance is now 0"; #2 resumes, `balance = 100 - 100` "(but 100 was the OLD value!)", "balance is now -100."*

---

## [83:32 – 85:57] Solutions: Locks, Mutexes & Channels

The video gives a deliberately brief tour of two well-known fixes, flagging that a full treatment belongs in an operating-systems text: "locks or mutexes" first. A Python example uses the `threading` library's lock: before the critical section runs, the code has to "acquire a lock" — the guarded region is also known by the technical term "mutual exclusion" (mutex). While one thread holds the lock and is executing inside the guarded section, every other thread calling that same function must wait for the lock to be released; only then can the next thread acquire it and proceed. This prevents the earlier lost-update and negative-balance scenarios "to certain extent."

A second, Go-specific mechanism is also introduced: **channels**. Instead of letting multiple goroutines directly mutate a shared variable, goroutines pass messages to each other instead, so that "only one particular go routine updates the value of that variable" — described as "another modern solution to the problem of race conditions."

The video deliberately scopes down its own ambitions here: understanding the deep mechanics of locks, mutexes, and channels is a bonus, not the actual point of the video — the stated goal all along was just making sure the viewer understands the IO-bound vs. CPU-bound distinction.

<img src="images/25_lock_code.jpg" width="800">

*[84:02] Python code: `lock = threading.Lock()`, `def increment(): with lock: counter = counter + 1  # Only one thread can be here`.*

<img src="images/26_solutions_overview.jpg" width="800">

*[85:25] Whiteboard headed "Solution," listing "(1) locks / mutexes" and "channels" (circled) as the two named solutions to shared-state race conditions.*

---

## [86:00 – 88:02] Summary & Key Takeaways

The closing summary restates the video's core map: IO-bound workloads that need high concurrency — web servers, API gateways, services that make many calls to other services — are best served by concurrency-oriented primitives: async/await (the event loop model) or goroutines (Go's virtual threads); modern Java's virtual threads are given as a further example of the same idea. CPU-bound workloads — number crunching, string/image/video manipulation, any heavy core processing — are better served by threads with genuine parallelism, which "is more efficient as compared to our event loop based architecture" for that kind of work.

Restated definitions: concurrency "lets your program stay productive to not waste CPU cycles while it is waiting for any kind of IO" (network card traffic, standard input/output, external API calls, database calls); parallelism "lets you use multiple CPU cores to do multiple things at the same moment of time." Most backend work "will lean heavier on the concurrency side not on the parallelism side," though some systems need both, or lean more on parallelism — and understanding the distinction is what lets an engineer "make the right decision" and choose the right tool for a given job.

<img src="images/27_summary.jpg" width="800">

*[87:15] Closing whiteboard recap listing the video's core vocabulary: "async/await" and "goroutine" written out, with "threads" and "parallelism" circled, as the presenter reviews the concurrency primitives covered across the video.*

---

## Key Takeaways

- A single-request-at-a-time server is a non-starter in production: with thousands of concurrent users, it either forces everyone else to wait or starts erroring out.
- The core waste concurrency fixes: a server blocked on IO (database/network/file/stdio) leaves its CPU completely idle; at ~3 billion instructions/sec, even a 100ms idle wait wastes ~300 million potential instructions. A typical mid-complexity API call can spend ~95% of its time idle waiting on ~5 network operations.
- **Parallelism** = executing multiple instructions at the literal same instant, which requires ≥2 CPU cores. **Concurrency** = structuring a program so it can start/pause/resume multiple tasks over time, achievable even on a single core. One-liner: parallelism does multiple things at once; concurrency deals with multiple things at once.
- **IO-bound** work (DB, network, file, stdio) is what concurrency targets; the number of CPU cores doesn't change the IO bottleneck. **CPU-bound** work (validation/JSON parsing lightly, image processing/encryption/JWT verification heavily) is what parallelism targets.
- There are two foundational OS-level mechanisms for doing multiple things at once — **threads** and **event loops** — and essentially every language-level concurrency feature (goroutines, async/await, virtual threads) is built on one of them.
- OS threads carry three real costs: memory (an ~8MB stack per thread on Linux), creation (a kernel system call, microseconds–milliseconds), and context switching (the biggest and most "unproductive" cost, ~1–10 microseconds per switch, compounding badly at high thread counts). This is why thread-per-request struggles at scale.
- The event loop model uses a single thread plus OS readiness primitives (epoll on Linux, kqueue on macOS/BSD) to monitor thousands of pending IO operations without per-task threads or context switches — at the cost of an absolute rule: never block the event loop with heavy CPU work.
- `async`/`await` and pre-ES6 callbacks are the same underlying mechanism; `async`/`await` is "just a syntactic sugar" that avoids nested "callback hell" for chained IO operations.
- Go's goroutines are a third model: a runtime-managed "virtual thread" scheduled by Go's own scheduler (tunable via `GOMAXPROCS`) on top of a small, fixed pool of real OS threads. Switching goroutines is a cheap pointer swap, letting programs run orders of magnitude more goroutines than OS threads.
- Under the hood, a JavaScript `async` function compiles to a state machine that advances one state per resolved `await`; this is why `await` only works inside `async` functions, and why blocking the event loop permanently stalls that state machine's progress.
- Shared mutable state is the root cause of concurrency bugs. The classic **lost update** race condition arises from an unsynchronized read-increment-write sequence across two threads. Critically, single-threaded `async`/`await` code is *not* immune: an `await` between a check and a later mutation on shared state (e.g. a balance check before a withdrawal) creates the same class of race condition.
- Standard fixes: **locks/mutexes** (mutual exclusion — only one thread may enter a guarded critical section at a time) and Go's **channels** (goroutines communicate by passing messages so only one goroutine ever mutates a given piece of state, rather than sharing memory directly).
- Bottom line: most backend systems lean concurrency-heavy (IO-bound majority) but still need parallelism for the CPU-bound minority (image/video processing, cryptography, ML) — knowing which is which drives the right architectural choice.

---

*Method: transcript and metadata fetched via yt-dlp; on-screen content mapped from YouTube storyboard sprite sheets, then captured at native 1920×1080 by downloading the stream and extracting exact-timestamp frames locally with PyAV.*
