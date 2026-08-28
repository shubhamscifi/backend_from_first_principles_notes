# 19. Graceful Shutdown

**Channel/Series:** Backend from First Principles — [Sriniously](https://www.youtube.com/watch?v=6rfBgphiCWM)
**Video:** [19. Graceful Shutdown](https://www.youtube.com/watch?v=6rfBgphiCWM)
**Duration:** 35:56 (2156s) **Uploaded:** 2025-09-19

**Description (as written by the uploader):**
> "Understand what exactly is graceful shutdown, why do we use it and why it is important. We will talk about process lifecycle, different kinds of signals like SIGTERM, SIGINT and SIGKILL and their importance."
> Join the Discord community: https://discord.gg/NXuybNcvVH
> Tags: #backend #nodejs #golang #softwareengineering
> "Nerd out about the history of technologies here": https://www.fascinatingtechhistory.xyz/

**Format:** Screen-recorded Excalidraw whiteboard (dark canvas, colored-pen annotations) with a webcam picture-in-picture of the presenter in the top-right corner, cutting twice to a VS Code editor + integrated terminal to walk through a real Go codebase ("tasker") and run a live demo. No official chapters were published for this video; the section breakdown below is derived from the whiteboard's own topic pages and the transcript.

**A note on assumption:** no chapter markers exist on this video, so the section titles/timestamps below are inferred from where the presenter visibly starts a new whiteboard "page" (Excalidraw canvas cleared/scrolled to a blank area) or cuts to code, cross-checked against topic shifts in the transcript.

---

## Table of contents

1. [Cold open — the payment-mid-shutdown scenario](#1-cold-open)
2. [What graceful shutdown means ("good manners")](#2-good-manners)
3. [Process lifecycle management](#3-process-lifecycle)
4. [Signals and IPC](#4-signals-and-ipc)
5. [SIGTERM in depth](#5-sigterm)
6. [Demo 1 — SIGINT caught live in the terminal](#6-demo1)
7. [SIGINT in depth ("user-initiated shutdown")](#7-sigint)
8. [SIGKILL — the "nuclear option"](#8-sigkill)
9. [Two pillars of graceful shutdown](#9-two-pillars)
10. [Connection draining](#10-connection-draining)
11. [Resource cleanup](#11-resource-cleanup)
12. [Code walkthrough — a real Go implementation](#12-code-walkthrough)
13. [Demo 2 — the full graceful shutdown, live](#13-demo2)
14. [Closing summary](#14-closing)
15. [Key takeaways](#key-takeaways)

---

<a id="1-cold-open"></a>
## 1. Cold open — the payment-mid-shutdown scenario `[0:00 – 1:43]`

The presenter opens with a scenario: "You're in the middle of processing a critical payment transaction and suddenly your server needs to restart for a deployment." Someone has pushed something to production and the server needs to redeploy itself.

He acknowledges that **zero-downtime deployment** techniques already exist to make sure "our existing server does not go down before our new server... comes up and is ready to receive traffic." But at the exact moment the new server is ready and the old server must stop receiving traffic and hand off to the new one, there's a critical window: what if you are mid-transaction at that exact moment?

Concrete example given: "you are in the middle of a e-commerce transaction, you are buying something from Amazon or Flipkart and Amazon server or Flipkart server needs to restart for some kind of deployment." The question: does the payment get lost "in the digital world," or does the customer get charged twice "because of some kind of race condition"?

He frames this as not a new problem — "This problem has been around since the start of servers and backends" — and the established solution is **graceful shutdown**: "We want to stop our server gracefully. We don't want to stop abruptly suddenly."

<a id="2-good-manners"></a>
## 2. What graceful shutdown means ("good manners") `[1:43 – 3:41]`

![Graceful Shutdown title and Good manners](images/01_title_good_manners.jpg)
*[3:40] Whiteboard: "Graceful Shutdown" (blue) with "Good manners" boxed below in pink — the video's two framing terms, drawn together before the next topic replaces them.*

The presenter's oversimplified framing: graceful shutdown means teaching the backend **"good manners"** — it "cannot stop abruptly when it is between a transition into a new deployment." Instead:

> "it politely finishes whatever it is doing. It finishes its ongoing conversations, says goodbye to all the guests and cleans up after itself, then finally closes the door."

He extends the analogy directly to a household scenario: "When you have guests over, when you're talking to them, when it's 9:00, when it's time to go to sleep, you don't just push your guests out of the door and slam the door on their face. There are some steps you have to perform."

He states the payoff of this whole topic up front: worrying about graceful shutdown "will give your application a very good user experience and also avoid issues like data corruption," specifically **double-charging the customer** and **the transaction getting lost** (and needing refund processing).

<a id="3-process-lifecycle"></a>
## 3. Process lifecycle management `[3:41 – 6:06]`

![Process Lifecycle Management diagram](images/02_process_lifecycle_os_app.jpg)
*[6:01] Whiteboard: "Process Lifecycle Management" with an "OS" box, a bidirectional arrow labeled "Protocol", and "Application" / "Communication" — the OS-to-app conversation model, drawn just before the canvas clears for the Signals topic.*

The presenter introduces process lifecycle management as the first foundational concept, "because your back end is an application which will run as a process in some kind of server in some kind of computer." Every application, whatever runs in an operating system, "runs as a process."

Like living things, every process has a life cycle: "when it starts, how it starts, when it ends, and how it ends." In his words: "they're born when the process starts and they live while the process is executing and they die when the process is terminated."

**Why this matters for graceful shutdown:** when the OS decides it's time for the application to stop, "it does not just pull the plug... It does not just kill the process. It follows a[n] established protocol... of communication." He frames it as a conversation between the OS and the application:

> "your operating system sends a message in the conversation like hey it's time for you to stop and your application returns a message that okay give me a few minutes or give me a few seconds realistically speaking then I'll stop myself or you can stop me."

Since this is a conversation between programs (not humans), "they don't understand text," so this whole communication "happens through a concept called **signals**."

<a id="4-signals-and-ipc"></a>
## 4. Signals and IPC `[6:06 – 9:16]`

![Signals, Unix, IPC, App handlers diagram](images/03_signals_unix_ipc_handlers.jpg)
*[8:47] Whiteboard: "Signals" (title, top edge, cut off by the canvas edge) with "Unix" below; on the right, "IPC" with an arrow to a "process(es)" note, an "MSG" box, and an "App handlers" bubble — the mechanism by which signals reach an app's registered handler.*

Signals are described as an important concept in **Unix operating systems** — "we mean all the Linux operating system... the Arch Linux, Ubuntu etc. and also Macs. Mac has also originated from a Unix core[,] a Unix kernel." He notes that when we talk about servers we almost always mean Linux: "99% of the time... whenever we deploy our application in some kind of server, some kind of cloud provider it usually selects a Linux operating system... You'll never see Windows except for some specialized use cases like Windows server etc."

Signals are Unix's mechanism for **IPC — interprocess communication**: "a technique using which two processes can communicate with each other with some established protocol."

The mechanism: the application "registers some handlers" — described as background code that continuously waits/listens for a signal. These handlers effectively tell the operating system: "when you want me to stop, send me this specific message and I'll handle it appropriately... using predefined protocols[,] using predefined steps." (Signals can't be plain human-readable text — "It is text which is just human readable... So it has to be some kind of message.")

He then names the two "major types" of signals he'll cover initially — **SIGTERM** and **SIGKILL** — before circling back later to add a third, SIGINT.

<a id="5-sigterm"></a>
## 5. SIGTERM in depth `[9:16 – 12:20]`

![SIGTERM, SIGKILL to Terminate with handler](images/04_sigterm_sigkill_terminate.jpg)
*[9:27] Whiteboard: "SIGTERM", "SIGKILL" (blue) both arrowed to "Terminate" (pink), with the "handlers" callout visible at top-right — signal names mapped to their plain-English meaning.*

**SIGTERM** = "signal" + "terminate." Definition given: "It is a polite way for your operating system to ask your application to shut down. It is not an extreme way. It is just a some kind of nudge." Analogy: "imagine you are standing and someone just comes from behind and just pokes at your shoulder." Meaning conveyed by the signal: **"hey excuse me, could you please finish up and leave"** — "a very gentle request," giving the application "an opportunity to complete whatever it is already doing."

What the application might be doing at that moment, for an HTTP backend: processing requests. The presenter gives concrete scale examples — "at a random point of time your back end is probably processing let's say 10 or 12 requests. And if your application is big enough... it is processing around 500 or 600 requests concurrently."

![Terminate, three-step SIGTERM procedure](images/05_terminate_three_steps.jpg)
*[12:00] Whiteboard: "Terminate" arrow at top (SIGTERM/SIGKILL peeking at the very top edge) above the three-step procedure: "① Finish existing requests → ② Clean up resources → ③ Exit."*

On receiving SIGTERM, the three steps are:
1. **Finish existing requests**
2. **Clean up resources**
3. **Exit**

(The presenter says he'll go deeper into steps 1 and 2 later — this becomes Sections 10–11 below.)

**Who sends SIGTERM?** "This signal is mostly used by deployment systems or process managers or orchestration platforms like Kubernetes etc. ... it can be a Kubernetes or something like **systemd** or **PM2**" (PM2 named explicitly as "a process manager"). These tools "use this signal which is sig term to properly let your application finish whatever it is doing and clean up and leave gracefully."

<a id="6-demo1"></a>
## 6. Demo 1 — SIGINT caught live in the terminal `[13:03 – 13:48]`

![Live terminal log after Ctrl+C](images/06_demo1_sigint_terminal.jpg)
*[13:36] VS Code + integrated terminal, project "tasker" (`apps/backend`, branch `main`, prompt shows handle "sriniously"). Full log of a live `task run` → `Ctrl+C` cycle, shown while the presenter narrates pressing Ctrl+C on his locally running Go backend.*

Before finishing the theory on SIGINT, the presenter demonstrates it live: "here I am running a back end... in my local, of course it is a go based back end and this is currently running, it is ready to accept request." He presses Ctrl+C: "if I want to close it, what do I do? I just press Control and C in my keyboard."

The full terminal output captured on screen (`task run` → `go run ./cmd/tasker`):
```
$ cd apps/backend
$ task run
task: [run] go run ./cmd/tasker
11:45AM INF config validation passed
2025-09-19 11:45:34 INF connected to the database environment=local service=tasker
2025-09-19 11:45:34 INF Starting background job server environment=local service=tasker
asynq: pid=4612 2025/09/19 06:15:34.626299 INFO: Starting processing
2025-09-19 11:45:34 INF starting server env=local environment=local port=8080 service=tasker
^C2025-09-19 11:46:16 INF closing database connection pool environment=local service=tasker
2025-09-19 11:46:16 INF Stopping background job server environment=local service=tasker
asynq: pid=4612 2025/09/19 06:16:16.727816 INFO: Starting graceful shutdown
task: Signal received: "interrupt"
asynq: pid=4612 2025/09/19 06:16:17.035485 INFO: Waiting for all workers to finish...
asynq: pid=4612 2025/09/19 06:16:17.035512 INFO: All workers have finished
asynq: pid=4612 2025/09/19 06:16:17.315674 INFO: Exiting
2025-09-19 11:46:17 INF server exited properly environment=local service=tasker
task: Failed to run task "run": exit status 1
~/p/P/tasker/a/backend (sriniously) main >
```

He points at the key line: "we have of course implemented graceful shutdown for this application, that's why we are logging whatever is happening in our app... let's focus on this part where it says that a signal has been received and the signal type is an interrupt signal."

<a id="7-sigint"></a>
## 7. SIGINT in depth ("user-initiated shutdown") `[12:20 – 15:29, resuming after Demo 1]`

![Interrupt, Ctrl+C, User initiated shutdown](images/07_ctrlc_user_initiated.jpg)
*[14:15] Whiteboard: "Interrupt" (title) above "Ctrl+C" and "User initiated shutdown" (circled/underlined in red) — this page was drawn starting ~12:20, interrupted by the Demo 1 cutaway, then resumed and completed after the demo.*

**SIGINT** = "signal" + "interrupt." He'd initially forgotten to mention it: "Second, I forgot about another important signal which is sig int." The most famous trigger: **Ctrl+C** — "If you have worked with any kind of command line applications... you have most probably used this... if you want to abruptly close it at that moment you can press Ctrl+C in your keyboard and that process is instantly stopped."

Because pressing Ctrl+C "requires a user, a developer to press some key," SIGINT is "mostly used during development environments" and is also called a **"user-initiated shutdown"** — as opposed to process-to-process communication (which normally uses SIGTERM instead, since it doesn't need a keypress).

Key point: **handle SIGINT the same way as SIGTERM.** "It does not matter whether your process, whether your back end is running in a development environment in your local and you want to stop it using Ctrl+C, versus if it is running in your cloud provider... inside an AWS EC2 instance and you are using a process manager called PM2." When it's time to stop the application, "you'll be using PM2 in some kind of **programmatic way or manually**." In the PM2/EC2 case, PM2 sends **SIGTERM**; locally with Ctrl+C, the shell sends **SIGINT**. "In both these cases, we will want to handle our shutdown process the same way. It does not really matter if a human is initiating it or a program is initiating it. ... the intention [is] we want to shut down... in a clean way, a graceful way."

<a id="8-sigkill"></a>
## 8. SIGKILL — the "nuclear option" `[15:29 – 17:44]`

![User initiated shutdown, SIGKILL](images/08_sigkill_nuclear.jpg)
*[17:15] Whiteboard: "User initiated shutdown" (orange, top) and "SIGKILL" (pink/red, underlined) — the final signal added to this board page before the canvas moves on to connection draining.*

**SIGKILL** = "signal" + "kill" — "exactly as it sounds... we want to instantly kill the application."

The defining property: **SIGKILL cannot be caught or ignored.** "This particular kind of signal, it cannot be detected by our application... or also it cannot be ignored, which means that you cannot say 'since I was not able to detect it... I'll just ignore it'... does not happen. So if your application is sent a kill signal, it will not be able to detect it and it has to stop at that particular moment. Nothing else happens. It just stops."

Analogy given: **"the nuclear option."** "This is the equivalent of[,] instead of doing this, clicking on your system icon and clicking on shutdown, you what you do, you just go to your power plug and you just pull the plug. That's it. Your computer just dies."

He ties this back to the stakes of the whole video: "this is why graceful shutdown is an important concept. If you don't respond, if you don't respect the polite signals" — SIGTERM and SIGINT — "which let you to finish whatever you are doing... clean up... and gracefully exit," then "eventually... you will receive a kill signal. So you will have to stop and you don't even get the opportunity to clean up after yourself."

<a id="9-two-pillars"></a>
## 9. Two pillars of graceful shutdown `[17:44 – 18:15]`

With all three signals covered, the presenter names the two things a graceful shutdown actually has to *do* once a shutdown signal arrives — the two steps briefly mentioned back in Section 5:

1. **Stopping in-flight requests** (connection draining) — Section 10
2. **Cleaning up resources** — Section 11

<a id="10-connection-draining"></a>
## 10. Connection draining `[18:15 – 26:29]`

![Connection draining board: SIGTERM/SIGINT, stop accepting connections, 30s timeout](images/09_connection_draining.jpg)
*[24:06] Whiteboard, fullest state of this page: "Connection draining" (title) / "Sigterms Sigint" (which signals trigger this) / "① Stop accepting new conne[ctions]" / a "30s" + "conns" timeout box — drawn cumulatively across roughly eight minutes before the canvas moves to resource cleanup.*

**"On-the-fly requests"** are defined as: "Your HTTP server, your back end... is able to process multiple requests at the same time or concurrently. So when it is time to stop your back end... it is possible that your back end is already processing a couple of requests. Now it can be 10, 12 or it can be hundreds or it can be thousands depending on the scale of your server."

**Restaurant analogy** (drawn on the board as "① Stop on-the-fly requests"): imagine being at a restaurant with friends when it has to close, whether for closing time (e.g., "10:30 11 in the night") or another reason. The restaurant "cannot just come up and turn all the lights off and... throw you out of the restaurant." Instead:
1. Staff at the reception/gate **stop allowing new customers** in.
2. Staff **announce to existing customers** — already having their meal — that it's closing time and give them "15 minutes, 20 minutes" to finish, pay the bill, pay the tip, and leave.

Mapped onto the backend, this whole process is called **connection draining**: on receiving a shutdown signal (SIGTERM or SIGINT), the first thing the application must do is **stop accepting new connections**, so it can focus on letting the existing, in-flight ones finish as soon as possible.

The **implementation differs by architecture**, though the high-level idea is the same three-step process (stop accepting new → finish existing → close):
- **HTTP servers:** stop accepting new HTTP requests and let in-flight requests complete.
- **Database applications** — the presenter notes this callback explicitly: "as we have already discussed in the previous videos, database is also a backend[,] it can be imagined as a back end... just not in the sense that we talk about when we are talking about an HTTP back end but it is still a back end. It is... still an application." For this kind of backend: finish all existing queries/transactions and stop accepting new ones before closing the connection.
- **WebSocket connections:** first notify clients that the connection is closing, then close the socket — "it cannot just close the socket abruptly."

**The timeout problem:** "you want to give the existing connections enough time to complete their work but you cannot really wait as long as they need. There should be some kind of limit." Most production/backend systems implement a timeout — commonly **30 seconds**, sometimes 60, "It depends on you." This is the **maximum duration** the system will wait; if "for some reason for some kind of **blocking operation**, you cannot finish within this window, then we'll be forcefully stopped" — "we do have a backup plan... There has to be some kind of limit and the timeout is that hard limit."

**Choosing the timeout is a design tradeoff:** "If it is too short, then you risk interrupting actual legitimate operations. But if it is too long, your whole shutdown process... becomes very sluggish and it eventually impacts your deployment speed[,] your system responsiveness." The right value "depends on your application's typical request duration and your operational requirements" — not a hard-and-fast 30/60-second rule; websockets or other more complex architectures may need a different number "which suits you and your system accordingly."

Finally, connection draining "also requires some kind of coordination between your load balancers and your service discovery systems" — it has to work with health-check systems and with registering/deregistering from service discovery. Service discovery is described briefly: "if you have deployed a set of applications... your backend, your database, your elastic search instance... how they connect with each other, how they communicate with each other[,] this part of the workflow is the responsibility of your service discovery tool."

<a id="11-resource-cleanup"></a>
## 11. Resource cleanup `[26:29 – 30:20]`

![Cleanup/Resource cleanup, OS/App network diagram](images/10_cleanup_network_diagram.jpg)
*[28:24] Whiteboard: "② Cleanup / Resource cleanup" with an "OS" node receiving multiple large arrows (inbound network connections) and connected by a line to "App Back[end]" — the OS mediating all inbound traffic before it reaches the application.*

Desk analogy: "if you have been having your coffee, you take out the cup and put it in the sink" and "manage some of our cables" before leaving for the day — "same in the context of our backend application."

**Resources named:** file handles, network connections, database connections, temporary files, caches, "or any other system resources that the application had acquired during its execution" — the application has to let go of these.

- **File handles:** accessing the filesystem gets you "a kind of handle... which you have to let go, which you have to clean up at some point[;] otherwise that handle will keep running and you will acquire more and more and more memory... you'll keep eating your RAM, random access memory[,] and at some point you will run out of it."
- **Network connections:** the OS is "the mediator" that receives all requests from the network card before they reach the application. Operating systems "limit the number of file handles... and also network connections a particular process can have open simultaneously" — failing to release connections leads to the same memory/performance problems as leaked file handles.
- **Database connections:** transactions in flight "either have to be committed or rolled back explicitly by your application," otherwise they "might get into an inconsistent state which might lead to things like deadlocks or data corruption."

**Cleanup order rule:** "we want to clean up resources in the reverse order of the way we acquired them." Example given: if you established a Redis connection, then a DB connection, "when you are giving up your resources, you should go the reverse order" — "so that we can prevent situations where we are not cleaning up... an operation which depends on the previous operation."

<a id="12-code-walkthrough"></a>
## 12. Code walkthrough — a real Go implementation `[30:20 – 33:22]`

The presenter breaks from the series' usual no-code format to show a concrete example: "I know that we typically avoid looking at code in this particular series. But just to give you some kind of context, you don't have to understand this code. I just want to show a pretty practical and realistic example so that we don't have just a very hollow understanding of the graceful shutdown procedure."

### `main.go` — registering the signal handler

![main.go: signal handler registration and shutdown sequencing](images/11_code_main_handler.jpg)
*[30:20] `apps/backend/cmd/tasker/main.go`, function `main`, lines 59–81, fully visible.*

```go
func main() {
    // Setup HTTP server
    srv.SetupHTTPServer(r)

    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt)

    // Start server
    go func() {
        if err = srv.Start(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            log.Fatal().Err(err).Msg("failed to start server")
        }
    }()

    // Wait for interrupt signal to gracefully shutdown the server
    <-ctx.Done()
    ctx, cancel := context.WithTimeout(context.Background(), DefaultContextTimeout*time.Second)

    if err = srv.Shutdown(ctx); err != nil {
        log.Fatal().Err(err).Msg("server forced to shutdown")
    }
    stop()
    cancel()

    log.Info().Msg("server exited properly")
}
```

Walkthrough, matched to the presenter's narration: "we are registering a handler during using some kind of context which is a golang concept, but we are waiting for interrupts from our operating system. And if we receive an interrupt, we call this function which is a shutdown function which is a graceful shutdown function." That is `signal.NotifyContext` registering the wait, `<-ctx.Done()` blocking until the signal arrives, and `srv.Shutdown(ctx)` being the "gracefully shutdown" call — all wrapped in a `context.WithTimeout` using a `DefaultContextTimeout` constant (the "hard limit" timeout discussed in Section 10).

### `server.go` — the `Shutdown` method

![server.go: Shutdown function closing HTTP, DB, and job server](images/12_code_server_shutdown.jpg)
*[31:21] `apps/backend/internal/server/server.go`, lines 90–117, `(*Server).Start` and `(*Server).Shutdown`, fully visible, no annotation.*

```go
func (s *Server) Start() error {
    return s.httpServer.ListenAndServe()
}

func (s *Server) Shutdown(ctx context.Context) error {
    if err := s.httpServer.Shutdown(ctx); err != nil {
        return fmt.Errorf("failed to shutdown HTTP server: %w", err)
    }

    if err := s.DB.Close(); err != nil {
        return fmt.Errorf("failed to close database connection: %w", err)
    }

    if s.Job != nil {
        s.Job.Stop()
    }

    return nil
}
```

Narration: "the first thing that we're doing is we are calling a method which is provided by our framework[s]... they internally stop... receiving additional connections and clean[] up and finish[] whatever the existing connection it has." That's `s.httpServer.Shutdown(ctx)` — the Go standard-library HTTP server's own graceful-shutdown method. "Then what we [are] doing? We are closing our database. Same way, the database also... stops receiving additional queries, additional transactions and... finishes the existing ones and... gives up whatever handle it has" — that's `s.DB.Close()`. Finally, "we are also cleaning up our background job processing server which is using ~~radius~~ [Redis]. So internally this function also closes our ~~radius~~ [Redis] connection" — that's `s.Job.Stop()` (the `Job` field wraps the **asynq** library, seen logging in the terminal demos).

### TCP / connection-pool explanation, annotated over the code

![server.go with hand-drawn App–Database TCP annotation](images/13_code_tcp_pool_annotated.jpg)
*[32:15] Same `Shutdown` function, now with a live annotation overlay: "App" (circled), "Da[tabase]", a connecting line labeled conceptually as the TCP link, and a folder/pool icon representing the connection pool.*

While pointing at the `s.DB.Close()` block, the presenter draws directly over the code to explain **why** a database connection needs a TCP link at all: "the way our backend and our database connect is through TCP... for our back end to connect to our database, it has to have a TCP connection which is an active connection running. That's the only way our back end can... communicate with our database." He connects this to **connection pooling**: "we have a number of these connections active with our database and we use a particular connection from this pool of connections to communicate with our database. When we want to close the database connections, the database first has to stop accepting new queries using these connections... It will finish whatever existing queries[,] existing transaction[s] that [are] already processing. Then we'll start closing all these paths one by one. That is exactly what we mean by cleaning up our database resources."

<a id="13-demo2"></a>
## 13. Demo 2 — the full graceful shutdown, live `[33:22 – 34:55]`

![Second live terminal run, full startup + Ctrl+C + shutdown log](images/14_demo2_final_terminal.jpg)
*[34:20] Same VS Code + terminal setup, a fresh `task run` invocation followed by Ctrl+C. Full shutdown log visible.*

He re-runs the demo against this exact code: "let's start our server[,] first[,] task run[,] and let me press Ctrl+C, which will send an interrupt signal to our back end. Then it can initiate the graceful shutdown procedure." Captured log:

```
$ task run
task: [run] go run ./cmd/tasker
12:22PM INF config validation passed
2025-09-19 12:22:42 INF connected to the database environment=local service=tasker
2025-09-19 12:22:42 INF Starting background job server environment=local service=tasker
asynq: pid=5957 2025/09/19 06:52:42.946333 INFO: Starting processing
2025-09-19 12:22:42 INF starting server env=local environment=local port=8080 service=tasker
^C2025-09-19 12:22:56 INF closing database connection pool environment=local service=tasker
2025-09-19 12:22:56 INF Stopping background job server environment=local service=tasker
asynq: pid=5957 2025/09/19 06:52:56.576808 INFO: Starting graceful shutdown
task: Signal received: "interrupt"
asynq: pid=5957 2025/09/19 06:52:57.551577 INFO: Waiting for all workers to finish...
asynq: pid=5957 2025/09/19 06:52:57.551623 INFO: All workers have finished
asynq: pid=5957 2025/09/19 06:52:57.773465 INFO: Exiting
2025-09-19 12:22:57 INF server exited properly environment=local service=tasker
task: Failed to run task "run": exit status 1
~/p/P/tasker/apps/backend (sriniously) main >
```

His read of the log, matching it line-by-line to the code: "It took some time since there are no in-flight requests. This is a pretty locally run back end. It was able to shut down instantly[,] but... it still took around 1 second of time before it could properly shut down." (The log confirms this: interrupt received at `12:22:56`, exited at `12:22:57` — about one second, matching the claim; the total server *uptime* before Ctrl+C was about 14 seconds in this run, down from 42 seconds in Demo 1.)

He walks through the log narratively: "for starting our server, we... [saw] connected to the database, starting our background job server, and finally we started our server. This was our start log... Then... the control C here[:] when we pressed our control C, the first thing that we did is we closed our database connection... we st[opped] our background job processing server[;] all these logs are coming from **async Q** [asynq], which is the background job processing library that we... are using[.] [W]hen it received the shutdown signal[,] when we called the method which shuts down all the ~~radius~~ [Redis] connections... it also logged some messages like starting gracefully shutdown, waiting for all workers to finish, all workers have finished[,] and exiting[,] and finally we log a message that the server has exited properly."

<a id="14-closing"></a>
## 14. Closing summary `[34:55 – 35:56]`

The presenter names the whole arc just demonstrated: "this whole workflow is called the **process life cycle** — starting and the running phase and the stopping phase — and this part is called the **graceful shutdown procedure**." He restates why it matters: "especially when we are deploying our applications[,] when we don't want to risk corrupting our inflight requests and corrupting our workflows... and providing a very good[,] a very delightful user experience to our customers, to our users."

He reiterates that understanding the code isn't the point of this series: "you don't really have to understand the code because most probably you'll be using some kind of library[,] some kind of framework[; it] can be Node[.js], can be Go, it can be Rust and Python, and most of the frameworks[,] they have these code[s] available which you can just copy and paste for implementing the graceful shutdown workflow." What matters is understanding *what exactly happens* during a graceful shutdown and *why* it's important — "That's why we talked so much about it in this [video]."

**No Q&A segment appears in this video** — it is a single continuous explainer with no audience questions.

---

<a id="key-takeaways"></a>
## Key takeaways

- **Graceful shutdown = "good manners":** on receiving a shutdown signal, an app must finish in-flight work, clean up resources, and only then exit — never stop abruptly mid-transaction.
- **Three signals, two categories:**
  - **SIGTERM** (signal + terminate) — polite request, sent by process managers/orchestrators (Kubernetes, systemd, PM2). Catchable, gives the app time to clean up.
  - **SIGINT** (signal + interrupt) — same intent as SIGTERM but triggered by a human via Ctrl+C; called a "user-initiated shutdown." Should be handled identically to SIGTERM.
  - **SIGKILL** (signal + kill) — the "nuclear option." Cannot be caught or ignored; the process dies immediately with zero cleanup, equivalent to "pulling the plug."
- **On SIGTERM/SIGINT, the app should:** (1) finish existing requests, (2) clean up resources, (3) exit.
- **Connection draining** = stop accepting new connections first, then let in-flight requests/queries/transactions finish, then close — implementation differs for HTTP (`Shutdown()`), databases (finish transactions before closing), and WebSockets (notify clients before closing the socket).
- **Timeouts are mandatory:** give in-flight work a hard deadline (commonly ~30s) — too short risks killing legitimate work, too long slows deployments; the right number depends on typical request duration and operational needs.
- **Resource cleanup covers:** file handles, network connections, database connections/transactions, temp files, caches — and must happen in the **reverse order of acquisition** to avoid breaking dependent cleanup steps.
- **Signals are Unix/Linux IPC**, not applicable the same way on Windows servers (which are rare in production backend deployments).
- **In practice, you rarely hand-roll this:** most frameworks/libraries across Go, Node.js, Rust, and Python ship ready-made graceful shutdown handling; the value is in understanding *why* it works the way it does.
- **Concrete demo evidence:** a real Go server (project "tasker") logs its shutdown sequence step by step — HTTP server shutdown → database connection pool close → background job server (asynq, Redis-backed) stop, waiting for all workers to finish before exiting — completing in about one second once the signal is received.

---

*Method: transcript and chapters/description via `yt-dlp` (no chapters published for this video); on-screen content mapped via YouTube storyboard sprite sheets (Excalidraw whiteboard pages + two code/terminal cutaways); frames captured at native 1920×1080 by downloading the video stream (format 299, 1080p60) and extracting exact timestamps locally with PyAV, refining each target with a ±1–2 min brightness/ink-density scan to land on the most complete state of each whiteboard page just before it was cleared or the view cut away.*
