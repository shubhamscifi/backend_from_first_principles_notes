# 18. Logging, Monitoring and Observability

**Channel:** Sriniously
**Video:** [18. Logging, Monitoring and Observability](https://www.youtube.com/watch?v=5PEuwgLOQQM)
**Duration:** 39:51 (2391s)
**Uploaded:** 2025-07-26 · **Views at capture:** 16,755
**Series:** "Backend from first principles" (video 18/25)

**Description (from uploader):** "Logging, monitoring, and observability are crucial for understanding the behavior of software systems. They provide insights into system performance, identify potential issues, and aid in debugging and optimization. And we will discuss all that in this video." The video is sponsored by **Sevalla** (a platform-as-a-service provider); the description links a referral offering **$50 in free credits**, a **Discord community** (`discord.gg/NXuybNcvVH`), and the uploader's side project "Fascinating Tech History" (`fascinatingtechhistory.xyz`). Hashtags: `#backend #nodejs #golang #softwareengineering`.

**No chapters were provided by the uploader** — the section breakdown below is derived from the talk's own structure (cross-checked against on-screen whiteboard pages and code files).

**Format note:** for most of the video the presenter draws on an **Excalidraw** whiteboard (visible URL: `excalidraw.com`) while narrating over webcam, then switches to a **Cursor** code editor (an AI-assisted VS Code fork — recognizable from the "Add to Chat / Quick Edit" popovers and "Background Agents / Launchpad" status-bar items) to walk through a real Go backend project, and finally to a live **New Relic** dashboard. The demo project is called **"Alfred"** — a to-do-list backend written in Go (module path `github.com/sriniously/alfred`, matching the channel name "Sriniously"), using the **Echo** web framework (`github.com/labstack/echo/v4`) and the **go-playground/validator** library. Git-blame annotations in the editor attribute the code to **"K Srinivas Rao."**

---

## 1. Overview

**[0:00 – 2:31]**

The presenter opens by framing the scope: "Logging, monitoring and observability. This is a huge topic and each portion itself" could be its own video. He stresses there are **no fixed rules** here: "It's more of a spectrum" — "We can never say that our product our company follows all the good logging monitoring and observability practices. There is no such thing as that." The intent of saying this up front is so viewers don't feel intimidated later by the many keywords, products, and tools used across the industry.

He also breaks a personal rule for this video: earlier videos in the series avoided showing code, but here he will show code, because "all these practices they are pretty closely related to code, how we implement them, how we follow these practices."

**Why this matters at all:** modern backend/full-stack applications run in a **distributed environment**, across different servers and regions, serving users spread across the world. Given that, teams need practices, tools, and methodologies to keep track of what's happening across all services and infrastructure.

---

## 2. Definitions: Logging, Monitoring, Observability

**[2:31 – 5:31]**

The presenter defines "keeping track" using a few key parameters:

- **Logging** = "we record record. So it's kind of a record all the events that are happening in our application." Logging is the practice of recording **every important event** in the application's life cycle: suspicious events, security-related events, and essentially "every important event that happens in our application." Each recorded event should carry **metadata** — e.g., "what was the user ID which triggered this particular request and what was the latency of this request and what particular method what particular function was triggered for this request." He explicitly notes these practices also apply to front-end/web applications, but the discussion is scoped to backend applications. He offers an analogy: "You can think of logs as kind of a journal or a diary your backend application maintains so that when the time comes we will know what happened, when happened, and exactly why."
- **Monitoring** = "exactly the same as the way it sounds... continuously checking the health and the performance of your system and tracking the patterns over time." Concretely this covers things like server CPU, server memory, requests processed per second, and the state of database connections (e.g., how many pooled DB connections are open). Monitoring means "having realtime data about our system. Not exactly real time but a few minutes differing" — most tools introduce **some delay (roughly 10–15 seconds)** rather than millisecond-level real time, because you don't want to overwhelm the whole observability system with constant per-millisecond data. Quote: "Monitoring basically means that having real time data real time we mean 10 15 seconds of delay."
- **Observability** = a system is "observable" if you can determine its internal state by looking at its external outputs: "we can call uh a system as observable if we can determine the internal state of the application by looking at different different parameters by looking at the external outputs." Observability formally rests on **three pillars** (see next section).

![Excalidraw whiteboard: title, then "Record" with a 10/15 annotation](images/01_record_diagram.jpg)
*[5:16] The whiteboard opens (at 0:05) with just the title "Logging, monitoring and observability"; by this point the presenter has added "Record" (illustrating the logging definition) with a circular annotation and "10 / 15" jotted alongside it, foreshadowing the ~10–15 second monitoring delay described above. Tool: Excalidraw (excalidraw.com).*

---

## 3. The Three Pillars: Logs, Metrics, Traces

**[5:31 – 9:06]**

"Observability... has three pillars. We like to call them as pillars because a system — a backend system — can only be called observable if all these three practices, if all these three components, are in place."

1. **Logs** — already defined: a record of important events across the request life cycle, application startup, and application shutdown.
2. **Metrics** — closely related to monitoring (expanded later).
3. **Traces** — "you can imagine traces as transactions. A trace basically means that we want some way of tracking at what point a request originated from one system." The origin could be a front-end system, a load balancer, or the backend application itself. From that origin point, a trace follows every component the request touches — e.g., a handler layer, a service layer, a validation layer, a repository layer, then the database layer. "A trace is basically a transaction including all the different components that it involves."

He flags that **observability as a practice is fairly modern** — only a few years old. A decade ago, the primary way of catching/preventing errors at the infrastructure level relied on traditional monitoring, whose limitation is that "monitoring only tells you that there is a problem" — you get alerts (e.g., via Grafana-configured alert rules) but "we cannot really do anything about it. We'll just get informed that there is something wrong with your application." Observability goes further: "it will inform you that there is something wrong with your application. But it will also tell you exactly what is wrong with your application" — provided logs, metrics, and traces have all actually been implemented.

![Three pillars diagram: Logs, Metrics, Traces](images/02_three_pillars.jpg)
*[7:32] Whiteboard: "① Logs ② Metrics ③ Traces" enumerated and circled — the three pillars of observability.*

---

## 4. How the Three Practices Work Together

**[9:06 – 14:41]**

Each of the three pillars produces one concrete, useful signal when debugging:

- **Logs** → tell you **what** happened, exactly.
- **Metrics** (from monitoring) → tell you about **patterns and trends**.
- **Traces** (from observability) → tell you about **component interactions** — how different parts of the system interacted for a given request.

![Logging / Monitoring / Observability — what each produces](images/03_practices_diagram.jpg)
*[11:14] Whiteboard: "① Logging ② Monitoring ③ Observability" circled, with "What h[appens]" leading to "Metrics → Patterns/trends" and "Traces → Component interact[ions]".*

**Metrics**, in detail: "different different parameters, different different realtime parameters and historical parameters that we can track about our system." Examples given: how many requests have been processed; how many requests have **failed** (a "failed" request is defined loosely here as "any request which gave the status code is more than 200" — i.e., non-2xx); if the app deals with a to-do list, how many to-dos were created and how many failed. These can be tracked either as historical data or as current numbers over a recent window (last 30 minutes, last 1 hour). Metrics are pre-configured, both in application code and in whatever logging/monitoring/observability tool is used.

**Worked example of the whole workflow** (his own words, paraphrased where the board text is illegible): imagine an alert is configured so that if the **error rate goes beyond 80%**, a message is sent to **Slack** via a webhook saying something is wrong with your API service. From there:
1. You go look at **metrics** and confirm the error rate actually is above 80%.
2. From the metrics you jump to the **logs** — e.g., in **Grafana** (open-source) or **New Relic** (proprietary) dashboards, clicking a metric can immediately surface the related logs (e.g., all the failed-request logs).
3. From a log entry — say one showing a 500-type error — you can jump directly into **traces**, seeing exactly which function the request started at, which functions it traveled through, and where it failed.

"Using this whole workflow you can find out exactly where things went wrong and you can instantly debug it. And that is the whole benefit of implementing this whole logging, monitoring and observability in your backend systems."

![Alert → metrics → logs → traces workflow diagram](images/04_workflow_diagram.jpg)
*[14:38] Whiteboard: a request (partially obscured by the toolbar) flows to an "80%" error-rate trigger → "Slack" alert → "metrics" → "logs" → "traces" → a boxed "500" (HTTP error code) feeding into a circled "X" (failure) and "New Relic." This is the presenter's sketch of the debug workflow described above.*

Open-source stack named for this workflow: **Grafana** (dashboard/front-end), **Prometheus** (metrics back end), **Promtail**, and **Jaeger** (traces) — collectively "the Grafana stack." Proprietary alternative: **New Relic** (used in this video's demo), **Datadog** also named later as a comparable proprietary option.

---

## 5. Sponsor Break: Sevalla

**[14:41 – 18:11]**

The presenter pauses to describe the video's sponsor, **Sevalla**, a platform-as-a-service (PaaS) provider comparable to **Netlify**, **Vercel**, and **Heroku**. Key points made about Sevalla:

- Supports deploying full-stack applications, databases, and custom applications (e.g., you could dockerize and deploy Grafana, Prometheus, Jaeger, and OpenTelemetry collectors yourself, connected to your backend over an internal network if deployed in the same region).
- After the first deploy, connecting a GitHub repo enables **auto-deploy** on pushes to the main branch via a GitHub bot.
- Runs on **Kubernetes**, on top of **GCP**, using GCP's **premium network tier**, abstracting away YAML files and container management.
- Three build options: **Nixpacks** (default; supports 20+ languages with better resource efficiency than traditional buildpacks), Heroku-compatible **buildpacks** (for easy migration off Heroku), and custom **Dockerfile** deploys.
- **Preview deployments**: opening a PR gets you an instant preview domain (a feature also offered by Vercel) — useful for teams and solo developers alike.
- Runs on **Google's infrastructure** with **Cloudflare's edge network**; static assets are cached across **260+ points of presence**. Internal service-to-service communication is free, and bandwidth is **33% cheaper than Vercel at $0.10/GB**.
- Sign-up link in the description gives **$50 of free credit**.

![Sevalla "Deploy around the globe" marketing page](images/05_sevalla_ad.jpg)
*[18:02] Sevalla's homepage, annotated live by the presenter: "Deploy around the globe" hero section listing **25 data centers** (GCP) and **260+ PoP servers** (Cloudflare), plus a "Bring any workload" section (public/private Git repo support, Dockerfile support, public/private Docker image deployments).*

---

## 6. Logging Levels

**[18:11 – 21:06]**

"Coming back to our discussion logging. Let's talk a little bit about logging" — the presenter reiterates that this is an informal, practical rundown rather than a formal-definitions lecture, then gets into the first concrete concept: logging levels, assigned per event, typically: **debug, info, warn, error, fatal**.

- **DEBUG** — used "when we are in development and we are trying to basically debug something... troubleshoot something and we need as much details about the behavior of the systems as possible." Debug logs "can be a bit overwhelming," so they're normally **disabled in production** and only enabled in development.
- **INFO** — "general application operations. The business events" — e.g., logging when a to-do gets created, or any general/successful operation.
- **WARN** — events "in between info and error... not a successful operation and this is also not critical enough that we want to add it as an error." Example given: if a user's authentication fails (wrong password), that's logged as a **warning**, not an error — "this is not our fault."
- **ERROR** — any kind of error: validation errors, failed database queries, etc. "This is the most common one. One of the reasons we use logging in the first place."
- **FATAL** — "pretty serious. Once you log something with the level fatal, your application mostly stops and it restarts depending on your infrastructure configurations... this is a very serious bug, a very serious issue and your application is shutting down."

![Logging Levels whiteboard: DEBUG, INFO, WARN, ERROR, FATAL](images/06_log_levels.jpg)
*[20:52] Whiteboard: "Logging Levels" with an ordered arrow list — DEBUG, INFO pointing one way, WARN, ERROR, FATAL pointing the other, sketching an escalating severity order.*

---

## 7. Structured vs. Unstructured Logging

**[21:06 – 23:52]**

Two ways logs get written:

- **Unstructured / console logs** — used in local development: human-readable, colorized, plain text. "It's easier to understand. It's easier to spot issues and it's easier to fix them." Wanted attractive/readable output during development.
- **Structured logging** — "JSON is the most popular format for structural logging." Instead of human-readable text, the log line is emitted as JSON carrying explicit fields (status, message, etc.). Reading raw JSON by eye in development is harder and "it's easy to miss issues, miss errors," so it's reserved for production, where logs get parsed by a **log management application** — e.g., the **ELK stack**, or the open-source **Loki / Promtail / Grafana** stack. Plain-text logs are inefficient/error-prone for these tools to parse and extract fields like user ID or request ID from, so production logging uses JSON specifically so these fields are trivially extractable.

Summary: "In development we use unstructured logging to make it user-friendly... In production, we log in JSON format so that it's easier for our tools, the log management tools, to parse our logs and give us the valuable insights."

![Structured vs. unstructured / Console vs JSON note](images/07_structured_vs_unstructured.jpg)
*[23:12] Whiteboard (scrolled down from the "① Console" heading above, partly cut off by the app's toolbar): "② Structured — { JSON: {...} }" with an arrow labeled "log mgmt" (log management), i.e., structured JSON logs feed a log-management pipeline.*

---

## 8. Code Walkthrough Setup

**[23:52 – 26:20]**

"Since we are mostly talking about practices, I think it is better to show how they actually work instead of just talking in theory." He shows the codebase of a **to-do list application**, backend written in **Go**, which follows the logging/monitoring/observability practices discussed, wired up to **New Relic** — described as "a complete solution for logging, monitoring and observability needs of different different systems." He contrasts it with the open-source **Grafana stack** (Grafana = dashboard/front-end; **Prometheus** = metrics back end; Promtail; Jaeger = traces): "if you want a simple integration, a simple workflow... if you don't have the team size, if you don't have the resources to maintain all these different open-source tools, then you can definitely go for something like New Relic." He asks viewers not to try to memorize or understand the code itself — the point is to see the *operations*, not the code.

---

## 9. Logger Configuration and Format Switching

**[26:20 – 28:15]**

The presenter opens the file that creates the application's logger before the server starts. Its `GetLogLevel()` method (Go, package `config`, file `backend/internal/config/observability.go`) decides the log level based on environment:

```go
func (c *ObservabilityConfig) GetLogLevel() string {
    switch c.Environment {
    case "production":
        if c.Logging.Level == "" {
            return "info"
        }
    case "development":
        if c.Logging.Level == "" {
            return "debug"
        }
    }
    return c.Logging.Level
}
```

— in local/development, more (debug-level) logs are wanted for troubleshooting; in production, only info-level and above. The same file also has a `Validate()` method that rejects an invalid logging level (must be one of `debug, info, warn, error`) and rejects a negative `SlowQueryThreshold`, plus an `IsProduction() bool` helper (`c.Environment == "production"`).

![GetLogLevel() function in observability.go](images/08_getloglevel_code.jpg)
*[26:26] Cursor editor, `backend/internal/config/observability.go`: `Validate()` (checking log level and slow-query threshold), `GetLogLevel()` (environment-based default), and `IsProduction()`. Git blame: "K Srinivas Rao (1 week ago)."*

The project's `.env` file sets the format explicitly. Under its "OBSERVABILITY CONFIGURATION" section: `ALFRED_OBSERVABILITY.SERVICE_NAME="alfred"`, `ALFRED_OBSERVABILITY.ENVIRONMENT="development"`; and under "LOGGING CONFIGURATION": `ALFRED_OBSERVABILITY.LOGGING.LEVEL="debug"`, `ALFRED_OBSERVABILITY.LOGGING.FORMAT="console"`, `ALFRED_OBSERVABILITY.LOGGING.SLOW_QUERY_THRESHOLD="100ms"` (this file also has a "NEW RELIC CONFIGURATION" section that begins with "New Relic APM", not shown in full).

By default the logging format is `console` (since it's a development environment). To demonstrate the difference, the presenter flips `LOGGING.FORMAT` to `json` and the environment flag toward production, then restarts the server (`task run` → `go run ./cmd/alfred`). The resulting structured log stream:

```
New Relic initialized for app: alfred
{"level":"info","service":"alfred","environment":"production","time":"2025-07-26 20:35:55","message":"database schema up to date, version 2"}
{"level":"info","service":"alfred","environment":"production","time":"2025-07-26 20:35:55","message":"connected to the database"}
{"level":"info","service":"alfred","environment":"production","time":"2025-07-26 20:35:55","message":"Starting background job server"}
asynq: pid=23454 2025/07/26 15:05:55.111166 INFO: Starting processing
{"level":"info","service":"alfred","environment":"production","port":"8080","env":"production","time":"2025-07-26 20:35:55","message":"starting server"}
```

He narrates: "we are getting all the logs in JSON format and it's great for production environments but it's not very readable... the first log is about connecting to database, the second one started the background job server, and the third one is starting the server" — then switches the format back to `console` to show the friendlier development output ("this is definitely more readable in our local environment").

![JSON-structured log output in the terminal](images/09_json_log_output.jpg)
*[27:22] Cursor's integrated terminal after `task run`, showing New Relic initialization followed by structured JSON log lines for DB migration check, DB connection, background job server start, and HTTP server start on port 8080. (Background tab: `backend/internal/validation/utils.go`, importing `github.com/go-playground/validator/v10`, `github.com/labstack/echo/v4`, and `github.com/sriniously/alfred/internal/errs`.)*

---

## 10. Instrumentation, OpenTelemetry, and the New Relic Middleware

**[28:15 – 29:39]**

Turning to monitoring/tracing: the app's router wraps a **New Relic middleware**. "Every time a new request comes it does something — it instruments the whole request." This introduces two terms:

- **Instrumentation** — "the practice of actually measuring different different attributes of your function," closely tied to what makes a system "observable."
- **OpenTelemetry** — "a standard. It is a recent addition and it provides a whole ecosystem of tools and SDKs and best practices and resources so that you can properly instrument your application." It's language-agnostic ("it does not matter what language that you're using whether it is Node.js or Golang, Python does not matter") — the community has built APIs/SDKs/tools for all major languages, and it's an open standard. Even when using a proprietary tool like New Relic, "we can definitely integrate an open telemetry collector so that we can have more control about how we are instrumenting our requests, how we are instrumenting our components." (Around 29:13 the presenter briefly showed the `opentelemetry.io` homepage in a browser tab — "High-quality, ubiquitous, and portable telemetry to enable effective observability," with "Traces, Metrics, Logs," "Drop-in Instrumentation & Integrations," "Open Source, Vendor Neutral" — alongside other open reference tabs for **New Relic**, **Grafana**, and **Prometheus**; not separately screenshotted here.)

He also mentions briefly looking at the **vendored New Relic Go agent source** (the `nrecho-v4` integration package) to show that its `Middleware()` function internally calls `config.App.StartTransaction(...)` and `txn.SetWebRequestHTTP(...)`, injecting the transaction into the request context — this is the library-level mechanism behind "instruments the whole request."

---

## 11. `CreateTodo` Service — Full Trace of a Request

**[29:39 – 33:52]**

"If we take a look at one function which is called create to-do — it is a service which creates a new to-do" — and traces the whole logging/monitoring/observability workflow through it, file `backend/internal/service/todo.go`. In the first statement, the function pulls the already-created New Relic transaction out of the request context: "in the first statement after the function starts executing we are taking out the transaction which we have put inside a context."

This prompts a detour to explain **where** that transaction actually comes from — the app's own `EnhanceTracing` middleware (`backend/internal/middleware/tracing.go`), which runs earlier in the request life cycle:

```go
func (tm *TracingMiddleware) NewRelicMiddleware() echo.MiddlewareFunc {
    if tm.nrApp == nil {
        // Return a no-op middleware if New Relic is not initialized
        return func(next echo.HandlerFunc) echo.HandlerFunc { return next }
    }
    return nrecho.Middleware(tm.nrApp)
}

// EnhanceTracing adds custom attributes to New Relic transactions
func (tm *TracingMiddleware) EnhanceTracing() echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            // Get New Relic transaction from context
            txn := newrelic.FromContext(c.Request().Context())
            if txn == nil {
                return next(c)
            }
            // Add custom attributes
            txn.AddAttribute("service.name", tm.server.Config.Observability.ServiceName)
            txn.AddAttribute("service.environment", tm.server.Config.Observability.Environment)
            txn.AddAttribute("http.real_ip", c.RealIP())
            txn.AddAttribute("http.user_agent", c.Request().UserAgent())
            // Add request ID if available
            if requestID := GetRequestID(c); requestID != "" {
                txn.AddAttribute("request.id", requestID)
            }
            // Add user context if available
            if userID := c.Get("user_id"); userID != nil { ... }
```

![EnhanceTracing middleware — adding attributes to the New Relic transaction](images/10_enhance_tracing_code.jpg)
*[31:00] Cursor editor, `backend/internal/middleware/tracing.go`: `NewRelicMiddleware()` (no-op if New Relic isn't initialized, otherwise delegates to `nrecho.Middleware`) and `EnhanceTracing()`, which pulls the transaction from context and attaches `service.name`, `service.environment`, `http.real_ip`, `http.user_agent`, and (conditionally) `request.id` and user context.*

"We have a middleware which is called enhanced tracing. And when this middleware is first triggered during the life cycle of a request, this is the first point of contact. Here we create a new transaction using the new relic method and we add some of the parameters like the service name which we take from our configuration. Then the environment whether it is local or production, the IP address and the user agent, the request ID we fetch the request ID and the user ID, the user email, tenant ID, etc." All of this information is attached to the New Relic transaction, which is then stored in the request context — so that by the time the request reaches the service-layer method (`CreateTodo`), a transaction is already available: "we already have a transaction which we have saved inside our context. We can use that transaction to proceed further. What happens with this workflow is a single request will have a trace which will start from that middleware where we are creating the transaction, then it will reach the validation layer, then it will reach the service layer, and all of this will be a single instance of a trace."

Back in `CreateTodo` itself:

```go
func (s *TodoService) CreateTodo(ctx echo.Context, userID string, payload *todo.CreateTodoPayload) (*todo.Todo, error) {
    txn := newrelic.FromContext(ctx.Request().Context())
    defer txn.StartSegment("todo.create").End()

    txn.AddAttribute("user.id", userID)
    txn.AddAttribute("todo.title", payload.Title)

    opLogger := middleware.GetLogger(ctx).With().
        Str("operation", "create_todo").
        Str("todo_title", payload.Title).
        Logger()

    if payload.Priority != nil {
        txn.AddAttribute("todo.priority", string(*payload.Priority))
        opLogger = opLogger.With().Str("priority", string(*payload.Priority)).Logger()
    }

    opLogger.Info().Msg("creating new todo")

    // Validate parent todo exists and belongs to user (if provided)
    if payload.ParentTodoID != nil {
        opLogger = opLogger.With().Str("parent_todo_id", payload.ParentTodoID.String()).Logger()
        txn.AddAttribute("parent_todo.id", payload.ParentTodoID.String())

        parentTodo, err := s.todoRepo.CheckTodoExists(ctx.Request().Context(), userID, *payload.ParentTodoID)
        if err != nil {
            opLogger.Error().Err(err).Msg("parent todo validation failed")
            txn.NoticeError(nrpkgerrors.Wrap(err))
            ...
```

![CreateTodo — transaction start, attributes, and validation entry](images/11_createtodo_start_code.jpg)
*[29:50] `backend/internal/service/todo.go`: the function retrieves the New Relic transaction from context, starts and defers ending a `"todo.create"` segment, attaches `user.id` and `todo.title` attributes, builds an operation-scoped `opLogger`, conditionally attaches a `priority` attribute/log field, logs an **info**-level `"creating new todo"` message, then begins parent-todo validation.*

The presenter narrates this line by line once he returns to it: "so in the first statement we try to take out the transaction from our context and this statement basically means that when this function returns we want to end this transaction for this particular segment, which is the to-do create service" (referring to `defer txn.StartSegment("todo.create").End()`). "Then since we [are in the] service layer we want to add two more attributes to this particular transaction. The user ID and the title of the to-do that the user has requested for. Then comes our login[g]. As we have discussed before, we want to log every single important event in our application... if a priority is passed in the payload... we are adding this attribute also to that transaction. It is available in the trace and we are also logging that."

A little further down (not separately screenshotted, but read directly off the code), the parent-child validation continues with a real example of the **WARN** level in production code:

```go
if !parentTodo.CanHaveChildren() {
    err := errs.NewBadRequestError("Parent todo cannot have children (subtasks can't have subtasks)", false, nil, nil, nil)
    opLogger.Warn().Msg("parent todo cannot have children")
    txn.NoticeError(nrpkgerrors.Wrap(err))
    ...
```

Then the function performs the actual database write and handles both outcomes:

```go
todoItem, err := s.todoRepo.CreateTodo(ctx.Request().Context(), userID, payload)
if err != nil {
    opLogger.Error().Err(err).Msg("Failed to create todo")
    txn.NoticeError(nrpkgerrors.Wrap(err))
    txn.AddAttribute("operation", "create")
    return nil, err
}

txn.AddAttribute("operation", "create")
txn.AddAttribute("todo.id", todoItem.ID.String())

opLogger.Debug().
    Str("todo_id", todoItem.ID.String()).
    Msg("Successfully created todo")

// Business event log
eventLogger := middleware.GetLogger(ctx)
eventLogger.Info().
    Str("event", "todo_created").
    Str("todo_id", todoItem.ID.String()).
    Str("title", todoItem.Title).
    Str("category_id", func() string {
        if todoItem.CategoryID != nil {
            return todoItem.CategoryID.String()
        }
        return ""
    }()).
    Str("priority", string(todoItem.Priority)).
    Msg("Todo created successfully")

return todoItem, nil
}
```

![CreateTodo — error path, success path, and the business event log](images/12_createtodo_end_code.jpg)
*[33:42] Same file, continued: on a repository error, the code logs at **error** level, attaches the error to the New Relic transaction via `NoticeError`, and tags the operation; on success it tags the transaction with the new `todo.id`, logs a **debug**-level "successfully created todo" message ("this will not be visible in our production systems or our production log"), and finally emits a dedicated **business event log** at **info** level — `"Todo created successfully"` — carrying the todo's ID, title, category ID, and priority.*

Summary of the pattern he draws out: "if we face any kind of error at this point we are logging that error again with the level of error, we are adding this error to our trace using this particular transaction, and we are also adding the attribute that this operation [is] create so that we can know that for this operation the result is an error. But if it is successful, then we are adding that the operation is create and we have created a to-do with this particular ID... And finally we are logging another important event which is a business event log for the operation to-do is created, and all the associated metadata with it."

---

## 12. New Relic Dashboard Walkthrough

**[34:23 – 37:54]**

Switching the `.env` values back to `production`/`json` so the JSON logs are visible in New Relic, the presenter opens the New Relic **"All Entities"** page and clicks into the **alfred** application. Initially: "since there was no activity in the last 30 minutes, there was no data to display here." To generate activity, he uses the project's built-in **OpenAPI/Swagger UI** to fire a "Get all todos" request.

![Swagger/OpenAPI test — GET /api/v1/todos returns 401](images/13_swagger_test.jpg)
*[34:57] The API reference UI at `localhost:8080/docs#tag/todo`: `GET http://localhost:8080/api/v1/todos`, "No authentication selected." Response: **6 ms, 107 B, 401 Unauthorized**, body `{"code":"UNAUTHORIZED","message":"Unauthorized","status":401,"override":false,"errors":null,"action":null}`. "Since we have not provided any token, we are getting an error of unauthorized" — fired a few times to generate data.*

After triggering a few requests, the **Summary** page for the alfred app populates:

![New Relic — application Summary metrics](images/14_newrelic_summary.jpg)
*[35:45] "Web transactions time": 970 μs (App server); "Apdex score": 0.2 [0.5] (App Server); "Throughput": 0.33 rpm average; "Errors" (error rate): **80% average** — matching the earlier whiteboard's "80%" alert threshold. Quote: "coming from our metrics, these things are called metrics... What is the average transaction time, the throughput, the errors — these are the metrics, actual numbers that we can see so that we can quantify the state of our system... From error, it's around 80% average."*

From metrics he drills into the **Errors Inbox**:

![New Relic — Errors Inbox occurrence detail](images/15_newrelic_errors.jpg)
*[35:25] Error message "Unauthorized" ("No stack trace"). **7 occurrences**, first seen 1 day ago, last seen 1 minute ago; tags `account:Account 6940393`, `accountId:6940393`, `language:go`. An associated **Logs** panel lists two entries timestamped `20:54:37.973` with messages "API" and "Unauthorized." Attributes include `accountId: 6940393` and `aggregateFacet: WebTransaction/Go/GET /api/v1/todos::*errs.HTTPError`; a Profiles section shows `transactionName` and `transactionUiName` (`/GET /api/v1/todos`) each at 100%.*

Clicking into the specific log entry surfaces the full field set:

![New Relic — expanded log detail](images/16_newrelic_log_detail.jpg)
*[36:17] Full log fields (New Relic's "Unformatted" view): `entity.name: "alfred"`, `environment: "production"`, `error: "Unauthorized"`, `error_code: "UNAUTHORIZED"`, `hostname: "Ks-Mac-mini.local"`, `ip: "::1"`, `level: "error"`, `message: "Unauthorized"`, `method: "GET"`, `newrelic.source: "logs.APM"`, `path: "/api/v1/todos"`, `request_id: "ddb4954a-9577-4beb-ab26-e2327a0143a9"`, `service: "alfred"`, `span.id: "e3bdd5b18382bcf7"`, `status: 401`, `time: "2025-07-26 20:54:23"`, `timestamp: 1753543463368`, `trace.id: "9f103507bdba1e6ee9cb91dcdf1667e7"`. Matches the presenter's own list almost verbatim: "this is the name of our application. There's the environment that was running on. This is the error code, who is unauthorized, the host name, the IP, the level of the error, the message, what is the method, the get method, what is the API route that we are trying to fetch, which is the /todos part, and the span ID, the timestamp, and everything related to this log."*

"This part is called a log. And this is also connected to a trace." Clicking through opens the **trace** view (not separately screenshotted): `GET /api/v1/todos`, app `alfred`, dated July 26 at 8:54pm, **Trace ID** `9f103507bdba1e6ee9cb91dcdf1667e7`, **1 span**, **trace duration 339.11 μs**, **backend duration 339.11 μs**. Interestingly, New Relic's automatic error grouping tags this trace with `error.group.name: "500"` and `error.group.message: "Internal Server Error"` even though the actual HTTP response was 401 Unauthorized — an artifact of New Relic's generic error-group classification rather than a mismatch in the app's own logs.

Back out to **Transactions** (also not separately screenshotted): a **Transaction overview** panel shows **62.20%** "most time consuming," **6.53 ms** slowest average response time, **100%** highest error rate, **0.333 rpm** highest throughput, and **90.91%** Apdex (by most dissatisfying). A "Top 20 transactions" list breaks down time by endpoint: `GET /static*` 62.2%, `GET /api/v1/todos` 25.1%, `GET /docs` 10.36%, `NotFoundHandler` 2.34%. "If we click on this /todos we can get all these different data for this particular transaction — different error rate, the different response time, and all these different data."

Finally, the **Go runtime** panel:

![New Relic — Go runtime instance metrics](images/17_newrelic_go_runtime.jpg)
*[37:50] "Go runtime instances (1)": host `Ks-Mac-mini.local`, response time (avg) **0.807 ms**, throughput **0.4 rpm**, error rate **0.85%**, **GC time per min 0.00035 ms**, **memory usage 3.7 MB**. Quote: "if we click on the go runtime, we can get more information about the system where our application backend application is actually running. This is the garbage collection time, the memory uses which is just 3 MB, the throughput, and the average response time."*

---

## 13. Closing Thoughts

**[37:54 – 39:48]**

"This is what I wanted to show in this video. The whole discussion about logging, monitoring and observability. This is just a practice and we implement these practices in a spectrum. We cannot say that a system is completely observable... logging and monitoring 100% of the parameters. But we implement this in a spectrum and we have different different tools to record and measure them."

Tool recap: open-source route = **Grafana**, **Loki**, **Prometheus**, **Jaeger** (traces); proprietary route = **New Relic**, **Datadog**, etc. "Using these services, whether it is open source or it is proprietary, we can get all these different information about the state of our service, the state of our application, the state of our infrastructure, different interaction of different different components." He notes this only works if you've actually implemented it in code first.

Final framing: "This whole workflow of logging, monitoring and observability is a collective effort. You as a developer have to do it on code level, and the infrastructure people, the DevOps people, they also have to have the correct setup so that they can collect, they can monitor all these metrics, and they can collect all these logs and traces." He closes: "There is not particularly [a] skill that you have to learn, but you have to keep in mind that this is a very important part of any production [system]" — the auto-generated transcript ends mid-sentence here (see Method note below); the video runs to 39:51 total.

---

## Key Takeaways

- **Logging, monitoring, and observability are practices, not fixed standards** — implemented "in a spectrum," never 100% complete.
- **Logging** = recording every important event with metadata (user ID, latency, function name, etc.) — a "journal or diary" for the backend.
- **Monitoring** = near-real-time (≈10–15s delayed) tracking of system health/performance (CPU, memory, requests/sec, DB pool state).
- **Observability** = being able to infer internal state from external outputs; rests on three pillars: **logs, metrics, traces**.
- Traditional **monitoring only tells you *that* something is wrong**; full **observability** (logs + metrics + traces together) tells you *what* is wrong and *where*.
- **Log levels**, in escalating order of severity: **debug → info → warn → error → fatal**. Debug is dev-only; fatal typically crashes/restarts the process.
- **Unstructured (console) logs** for local development readability; **structured (JSON) logs** for production, so log-management tools (ELK, Loki/Promtail/Grafana) can parse fields reliably.
- **Instrumentation** = measuring attributes of your code's behavior; **OpenTelemetry** is the open, language-agnostic standard/ecosystem for doing this, usable alongside proprietary tools like New Relic.
- In the demo app ("Alfred," Go + Echo + New Relic), a middleware (`EnhanceTracing`) creates a New Relic transaction per request and tags it with service name, environment, IP, user agent, request ID, and user context; the service layer (`CreateTodo`) then layers on more attributes, structured logs at info/warn/error/debug levels, and a dedicated "business event log" on success.
- The debug workflow in practice: an **alert** (e.g., error rate > 80%) fires to Slack → check **metrics** → drill into related **logs** → drill into the **trace** for that request → find exactly where and why it failed.
- Open-source stack: **Grafana + Prometheus + Loki/Promtail + Jaeger**. Proprietary stack: **New Relic, Datadog** (simpler to adopt without a dedicated observability team).
- This is a **collective effort**: developers instrument code; DevOps/infrastructure teams provision the collection/monitoring pipeline.

---

## Method / Notes on This Capture

- Frames were captured locally: the 1080p60 video stream (`yt-dlp` format `299`) was downloaded and exact frames were pulled with PyAV, then reviewed at full 1920×1080 resolution before selection.
- The whiteboard tool is **Excalidraw**; some annotation strokes near the top of a couple of diagrams are partially hidden behind Excalidraw's own toolbar (a fixed UI element, not a presenter occlusion) — where illegible, this is described in prose rather than quoted.
- In the "workflow diagram" (image 4), a short handwritten annotation near "req." at the top-left is not reliably legible even at full resolution; it is described only generally (as part of the alert/request flow) rather than transcribed.
- The auto-generated English captions (fetched via `yt-dlp`'s json3 track) end mid-sentence at 39:48 ("...important part of any production"); this appears to be where the source caption track itself stops, a few seconds before the video's actual end (39:51). No words were fabricated to complete the sentence.
- All code excerpts reproduced in this document were transcribed directly from full-resolution editor screenshots (not OCR'd automatically) and cross-checked against the presenter's narration for consistency.
- Two additional distinct dashboard screens were viewed but not embedded as separate images (to keep the image count proportionate to the video's ~40-minute length): the **trace detail** view and the **Transactions** overview — their key figures are transcribed directly into §12 above.
