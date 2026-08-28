# Transcript — 1. Roadmap for backend from first principles

Source: YouTube auto-captions (json3), fetched via yt-dlp. Channel: Sriniously. Video: https://www.youtube.com/watch?v=0Rwb4Xmlcwc

ASR note: several terms are consistently mis-transcribed by the auto-captioner. Read as follows: "resting" = a string, "aack rback reback" = ACL/RBAC/ABAC-style access control terms (garbled), "course"/"cost flow" = CORS, "eags" = ETags, "prot off"/"protuff" = Protobuf, "der serialization" = deserialization, "cud"/"crud" = CRUD, "badge processing" = batch processing, "squaring" = querying, "cud operations" = CRUD operations, "sttp" = HTTP, "enro" = ngrok, "STP" = Stripe, "TWU" = Twilio, "Kubernetes"/"kubernetes" spelled out as heard, "cen"/"Corden" = Redocly/similar OpenAPI tooling (unclear which tool is meant), "Sen Postman" = Swagger/Postman, "golang"/"goang" = Go (the language), "orm"/"ORS" = ORM(s), "sigor signant and sill signals" = SIGTERM/SIGINT/SIGKILL (garbled), "Ausskating"/"a skating" = obfuscating, "AWSs 3" = AWS S3, "jws" = JWT(s). Quotes below are left verbatim (uncorrected) per transcription; corrections are only supplied in NOTES.md prose, never inside quotation marks.

```
[0:00] backend engineering is a very wide scope
[0:03] and when I say backend engineering it is
[0:07] much more than building a set of crud
[0:09] apis the way I think backend engineering
[0:12] is about building reliable scalable fall
[0:15] tolerant and maintainable code bases and
[0:19] efficient
[0:20] systems and if one were to start today
[0:25] to learn back in development there are a
[0:27] lot of resources and
[0:30] at least 1,00
[0:31] resources but how do you decide what to
[0:34] learn how do you prioritize how do you
[0:36] see the big picture when and how all
[0:39] these different concepts come together
[0:41] and this is the reason it takes people
[0:43] years to get their head around a lot of
[0:45] these Concepts and principles because
[0:48] people primarily start with a limited
[0:50] scope of training uh whether it is from
[0:52] a college or a boot camp or a simple cop
[0:56] course and they eventually build onp top
[1:00] of that with trial and error and with
[1:01] help of other developers over time now I
[1:04] am a backend engineer and I have faced
[1:08] this struggle initially when I started
[1:10] out I had to constantly search for
[1:12] resources learn from other developers I
[1:15] have read a lot of books on backend
[1:16] development I have studied hundreds of
[1:19] open- source code bases to see how
[1:22] people in the industry are building
[1:23] stuff and it was a very timec consuming
[1:26] procedure and the second problem is
[1:29] people start with backend development
[1:31] from a particular language or Frameworks
[1:34] point of view it could be Express or
[1:37] spring boot or Ruby on Rails and the
[1:41] problem with that is you look at the
[1:43] problems that you solve with the lens of
[1:45] your particular language and ecosystem
[1:48] and there are blind spots in that let's
[1:50] imagine you have to switch to a
[1:52] different language let's say you were
[1:54] working with rubyan rails for years and
[1:56] one day your company decided to migrate
[1:58] to golang for performance reasons in
[2:00] that situation how much of your
[2:02] knowledge can you transfer if you don't
[2:05] understand the underlying systems so
[2:08] here I have decided to put together a
[2:10] comprehensive list of videos which are
[2:13] based on foundational concepts of a
[2:15] backend system and these are from
[2:17] various books that I've read over the
[2:18] years the open source code base we'll
[2:20] start with a very high level
[2:22] understanding of how backend systems
[2:24] work behind the scenes we'll look at how
[2:27] request from browser flows through
[2:29] different hops the network firewalls
[2:31] over the internet and how it is routed
[2:34] to our backend server that is situated
[2:36] in a remote AWS server and how it
[2:39] responds to that request and we'll look
[2:41] at what the response looks like and that
[2:44] should give us a pretty vivid idea of
[2:47] how systems communicate how a client
[2:49] communicates with a server and how the
[2:51] server responds from there we'll move to
[2:53] understanding HTTP protocol what is the
[2:56] role it plays and how the communication
[2:59] is established through HTTP and how HTTP
[3:03] raw messages look like and what are the
[3:05] HTTP headers what are the role of the
[3:07] headers the different types of headers
[3:09] like request headers or representational
[3:12] headers General headers and security
[3:14] headers and we'll look at different
[3:16] types of HTTP methods like get method
[3:18] post put delete and when to use them and
[3:21] what are the semantics and what are the
[3:23] principles behind them we'll look at
[3:25] what is the cost flow and how does it
[3:28] work we'll look at how simple request
[3:30] defers from a pre-flight request and how
[3:33] a pre-flight request FL looks like from
[3:35] our browser to the server and back to
[3:36] our browser we'll look at HTTP responses
[3:39] the structure of it and different status
[3:41] codes that server returns and when to
[3:44] return which type of code and what are
[3:46] the most commonly used HTTP status codes
[3:49] then we'll look at HTTP caching what are
[3:51] the different types of caching
[3:53] techniques using HTTP we have eags we
[3:55] have uh max age headers then we'll look
[3:58] at the differences between http 1. 1 and
[4:00] HTTP 2.0 and HTTP 3.0 and what are the
[4:03] differences between them we will look at
[4:05] how content negotiation looks like
[4:07] between client and server using
[4:08] different headers we'll see how
[4:10] persistent connections work in HTTP
[4:12] we'll look at HTTP compression different
[4:14] types of compression techniques like
[4:15] gzip and deflate and BR and which is the
[4:19] commonly used technique we'll see the
[4:21] security aspect of it the SSL TLS and
[4:24] htps then we'll move on to routing how
[4:26] routing Maps URLs to server side logic
[4:29] and what is the connection between
[4:30] routing and HTTP methods different
[4:32] components of routes like path
[4:34] parameters and query parameters
[4:36] different types of routes static routes
[4:38] Dynamic routes nested routes
[4:40] hierarchical routes catchall Wild Card
[4:42] routes and regular expression based
[4:44] routes how to do API versioning using
[4:46] HTTP different types of versioning
[4:48] techniques we'll see what is the best
[4:49] way to deprecate it outout and what are
[4:51] the best practices in the industry we
[4:53] look at the benefits of Route grouping
[4:55] and how it helps with versioning
[4:57] permissions and shared middleware we'll
[4:59] see how to secure routes how to optimize
[5:02] route matching performance then we'll
[5:04] move on to serialization and der
[5:05] serialization this basically means how
[5:08] before sending it over to the network
[5:10] our server translates the data into a
[5:12] particular format and after receiving
[5:14] the data from uh let's say client over
[5:17] the internet and how and how it
[5:19] translates the data received from the
[5:21] client over the internet to its own
[5:22] native format that is called DC
[5:24] realization and we will see what is the
[5:26] need of it and how it helps with the
[5:28] interoperability standard the different
[5:30] formats that are used in serialization
[5:33] der serialization we have text based
[5:34] formats which is Json or XML we have
[5:37] binary formats which is prot off and
[5:40] what are the performance differences
[5:41] between these two and when to use which
[5:44] one we'll look at how different
[5:45] programming languages Implement
[5:46] serialization and der serialization we
[5:48] will explore a popular text based format
[5:50] for serialization and der serialization
[5:52] which is Json the structure of Json the
[5:54] different data types like strings
[5:55] numbers booleans arrays and objects how
[5:58] realization of nested objects and
[5:59] collections are handled in Json how DC
[6:02] serializing into data structures the
[6:04] native data structures works like in
[6:06] let's say python dictionary or goang
[6:08] structs or JavaScript object what are
[6:11] the common errors while dealing with
[6:12] Json like handling missing or extra
[6:14] Fields dealing with null values or date
[6:17] serialization issues and time zone
[6:19] issues and how to implement custom
[6:22] serialization while before sending or
[6:24] serializing data into Json we'll look at
[6:27] error handling and serialization der
[6:28] serialization for example invalid data
[6:31] data conversion errors unknown Fields
[6:33] look at the security concerns if it like
[6:34] injection attacks why to do validation
[6:37] before DC realization and validating
[6:39] Json schemas before processing data
[6:42] using Json schema validation we'll see
[6:44] the performance aspect of it like
[6:46] reducing the serialized data through
[6:47] compression and eliminating unnecessary
[6:50] Fields like serialization performance
[6:52] between text based and binary formats
[6:54] like Json versus protuff the tradeoffs
[6:57] between readability and performance
[6:58] because in text based format you can
[7:00] easily check the payload and see that
[7:03] does not work the same in binary formats
[7:05] but binary formats are faster so when
[7:07] you you use a binary format and when you
[7:09] use a text Bas format that is a valid
[7:11] trade-off then we'll move to
[7:12] authentication and authorization why do
[7:14] we use it different types of
[7:16] authentication like State full State L
[7:18] we have basic authentication better
[7:21] token authentications we'll look at
[7:22] sessions jws cookies we'll Deep dive on
[7:25] oo protocol and open ID connect we'll
[7:28] see how API keys work how multiactor
[7:30] authentications work what is salting
[7:33] hashing and different cryptographic
[7:34] techniques used in authorization we'll
[7:37] explore aack rback reback we'll look at
[7:40] what are the best practices in security
[7:42] like securing cookies avoiding csrf xss
[7:46] mitm like audit logging which basically
[7:49] means recording authentication
[7:51] authorization events for Audits and
[7:54] monitoring failed login attempts
[7:55] privilege escalation and access to
[7:57] sensitive resources we'll look at a
[7:59] skating authenticated related error
[8:01] messages preventing information leakage
[8:03] to attackers through detailed error
[8:04] messages like handling edge cases for
[8:07] example consistency in responses across
[8:09] different failure modes like rate
[8:10] limiting and account lockout we'll see
[8:12] how to avoid timing attacks for example
[8:14] attackers can exploit time differences
[8:16] in error responses to infer valid
[8:19] credentials for example an error for a
[8:21] wrong password might take longer than an
[8:23] error for a valid username because to
[8:25] check for a password you have to do some
[8:28] kind of hashing uh or uh some use some
[8:31] kind of cryptographic technique which
[8:32] takes a little bit of time so people can
[8:35] General the tiny bit of timing
[8:38] difference between them and guess
[8:40] passwords even though that's very
[8:42] difficult but we don't want to keep any
[8:44] security Halls then the next topic we'll
[8:46] explore is validation and transformation
[8:48] the different types of validation like
[8:49] syntactic validation for example
[8:51] checking whether resting is a email or
[8:53] not whether it is a valid phone number
[8:55] or not or whether it is a valid date
[8:57] format or not there is semantic valid
[8:59] for example a date uh a date of birth
[9:02] cannot be in the future or the age of a
[9:06] person should be between one and 120
[9:08] these are called semantic validations
[9:10] then we have type validation for example
[9:13] checking the input values match expected
[9:15] types whether it is a string or not
[9:17] whether it is an integer or not whether
[9:19] it is an array or not whether it is an
[9:20] object or not these types of checks are
[9:22] called type validation we'll see what
[9:24] are the best practices for validation
[9:26] what is the difference between client
[9:28] side validation and what is the of
[9:29] server side validation the importance of
[9:31] server side validation even if client
[9:33] side validation is already implemented
[9:35] because client side validation improves
[9:37] user experience by providing instant
[9:39] feedback but server side validation is
[9:41] the true security implementation because
[9:43] that is the gateway to your business
[9:45] logic we'll look at the importance of
[9:47] failing fast by reducing unnecessary
[9:49] processing by returning early and we'll
[9:51] look at uh why to keep consistency
[9:53] between front end validation and backend
[9:55] validation then there is Transformations
[9:58] for example type casting converting
[9:59] string to number or number to string
[10:01] because uh in query parameters or path
[10:04] parameters whatever we receive is a
[10:05] string but let's say we are expecting an
[10:08] ID field which is a number so before we
[10:10] send it to our handlers we have to
[10:11] convert that string into a number so
[10:13] that step is called a transformation
[10:15] which we have to take care of in our
[10:17] validation Pipeline and different date
[10:19] formats for example the front end might
[10:22] send a different format or we might be
[10:23] expecting a time stamp so that also has
[10:26] to taken care of in the validation
[10:28] pipeline then there is normalization for
[10:31] example converting an email to lower
[10:32] case or trimming white space from a
[10:34] string or adding country code to a phone
[10:37] number these are called normalizations
[10:39] then there is sanitization for security
[10:41] issues for example we have to sanitize a
[10:44] string that is submitted by the user to
[10:46] prevent attacks like SQL injection then
[10:49] there is complex validation Logic for
[10:51] example relationships let's say User
[10:53] submitted a form and it has two Fields
[10:55] one is password and another is confirm
[10:57] password so we have to check whether the
[10:59] two strings are the same or not so that
[11:01] is a relationship based validation then
[11:04] there is conditional validation so let's
[11:05] say in the form there are two Fields one
[11:08] is partner name and the second is
[11:11] married which is a Boolean true or false
[11:14] so a partner field might only be
[11:16] required if the married is true so that
[11:18] is a conditional validation so these
[11:20] kinds of checks we have to do then there
[11:22] is chain validation like converting a
[11:23] string to lower case then roving special
[11:26] characters and then checking its length
[11:28] then we'll look at error handling in
[11:29] validation like sending meaningful error
[11:31] messages to front end so that the user
[11:33] can fix them and aggregating all
[11:35] validation errors in one response for
[11:37] client side display or Aus skating error
[11:40] messages so instead of saying invalid
[11:42] password we'll have to say invalid
[11:43] credentials to prevent different types
[11:45] of attacks then we will see how to
[11:47] gracefully handle failed Transformations
[11:49] for example an invalid Json and a failed
[11:52] date conversion and how to let the user
[11:54] know in a meaningful message then we'll
[11:56] look at the performance trade-offs of
[11:58] validation and how to optimize it by
[12:00] returning early avoiding redundant
[12:02] validations then our next topic is going
[12:05] to be middleware we'll look at what is a
[12:08] middleware and when to use them what are
[12:10] the common use cases of middlewares the
[12:12] role of a middleware in a request cycle
[12:14] for example a pre-quest middleware or a
[12:17] post response middleware the flow of
[12:19] middlewares for example techniques like
[12:21] chaining a middleware is executed in a
[12:23] sequence passing control to the next
[12:24] middleware until request reaches its
[12:26] final Handler how to order middleware is
[12:28] appropriate for example we have to go in
[12:30] this order we have to log the request we
[12:32] have to check whether the user is
[12:34] authenticated or not we have to do
[12:36] validation and we have to do route
[12:38] handling and then we have to do error
[12:40] handling so this order matters in
[12:42] middleware flow we'll see how the next
[12:44] function Works in middleware and exiting
[12:47] middleware early how middleware can SE
[12:50] circuit the request pipeline by handling
[12:51] 404 errors we'll look at some of the
[12:54] common middlewares like security
[12:55] middlewares which add security headers
[12:57] like X content type or strict Transport
[13:00] Security or content security policy or
[13:02] middlewares which add appropriate course
[13:05] headers to every single request or
[13:07] response and middleware to avoid csrf
[13:10] attack middleware to rate limit then we
[13:12] have authentication middleware to reuse
[13:15] the route protecting logic across our
[13:18] apps then we have logging and monitoring
[13:20] middlewares for request logging or
[13:21] structur logging for observability or
[13:24] easier debugging in production then we
[13:26] have error handling middlewares which
[13:28] catches and form mats application Level
[13:30] errors for consistent API responses then
[13:32] we have compression or performance
[13:34] related middlewares which basically
[13:35] compresses response bodies to reduce the
[13:37] size of data sent over the networks then
[13:39] we have data passing middleware passing
[13:41] incoming request bodies like Json URL
[13:43] encoded forms and file uploads handles
[13:45] multiplatform data for the file uploads
[13:48] then we'll look at the performance and
[13:49] scalability aspect of middleware like
[13:52] what are the best practices to keep
[13:53] middlewares lightweight and efficient
[13:55] ensuring middleware is applied in the
[13:57] correct order or how how middleware
[13:59] order can affect the performance and
[14:01] security of the application the next
[14:03] topic is going to be request context
[14:05] request context basically means the
[14:07] metadata that is often passed through
[14:10] application middlewares controllers and
[14:12] services it is kind of a request coped
[14:15] State right the state is only valid for
[14:18] that request so here we'll explore the
[14:20] life cycle of a request maintaining
[14:22] State for the duration of a request
[14:24] sharing data across different layers of
[14:26] the application without coupling how
[14:28] context provides a temporary request
[14:29] scoped State we look at what are the
[14:31] different components of a request
[14:33] context the request metadata for example
[14:35] the HTTP method the URL headers the
[14:37] query parameters and the body and there
[14:39] is the session and user information for
[14:41] example in the authentication middleware
[14:43] we fetch the user information and then
[14:45] we add it to the request context so for
[14:47] that request scope the users information
[14:50] is injected into the context then we
[14:52] have tracking and loging information
[14:53] like unique request IDs or Trace IDs
[14:56] then we have request specific data like
[14:58] custom data in injected during the
[14:59] request life cycle like caching data
[15:01] permission checks we'll look at what are
[15:02] the use cases for example authentication
[15:05] rate limiting tracing logging we'll
[15:07] explore the connection between
[15:08] middlewares and request contexts we'll
[15:09] see what are the different types of
[15:11] timeouts the request timeouts custom
[15:13] timeouts cancellation signals we'll see
[15:15] what are the best practices like keeping
[15:17] it lightweight to prevent memory
[15:18] overhead ensuring context data is
[15:20] cleaned up after request life cycle to
[15:22] prevent memory leaks avoiding tightly
[15:24] coupling components through context or
[15:26] over relying on it for passing data then
[15:28] we'll move to handlers and controllers
[15:30] the MVC pattern and what handlers and
[15:32] controllers and services the
[15:34] responsibilities of all of them and
[15:36] reducing code with middleware then we
[15:38] have centralized error handling in
[15:39] handlers and consistent success and
[15:42] error message formats and how to
[15:43] implement them in controllers then we'll
[15:46] look at the different types of crud
[15:47] operations like how cud operations map
[15:50] HTTP methods and what are the common
[15:52] apis associated with each method for
[15:54] example post method is usually used for
[15:56] creation and submissions and the status
[15:59] code is usually 2011 created or a400 if
[16:03] it's a bad request and get requests are
[16:05] usually associated with fetching a list
[16:07] of resources or fetching a single
[16:08] resource and we have put and Patch to
[16:11] update resources and delete to delete
[16:14] resources we look at how to implement
[16:16] pagination and how to implement a search
[16:19] API how to do sorting and how to do
[16:21] filtering and we'll see what are the
[16:23] best practices for example strict
[16:25] validation consistent response
[16:26] formatting limiting payload redacting
[16:29] sensitive Fields error handling
[16:31] authentication and authorization then
[16:33] we'll explore what is the restful
[16:34] architecture and what are the best
[16:36] practices for implementing rest apis the
[16:39] principle of Designing apis around
[16:41] resources and sticking to sttp semantics
[16:44] and best practices for filtering and
[16:46] pagination uh what are the different
[16:48] types of versioning like URI versioning
[16:50] header versioning query string media
[16:52] type we'll see how to design apis with
[16:54] open API spec in mind you'll see content
[16:57] negotiation capturing exceptions and
[16:59] providing meaningful messages supporting
[17:02] client side caching e taxs and
[17:04] optimizing large requests and responses
[17:06] after that we'll move on to a very
[17:08] important topic which are databases in
[17:10] databases we'll look at relational and
[17:12] non-relational what are the differences
[17:14] and to when to use which we look at some
[17:16] of the theoretical Concepts like acid
[17:18] and cap theorem we'll take a look at
[17:20] basic quering and joints and database
[17:22] design best practices like schema design
[17:25] indexing we look at different
[17:26] optimization methods like query
[17:28] optimization caching connection pooling
[17:30] then we have data Integrity like
[17:33] constraints and validations transactions
[17:35] and concurrency we'll see how ORS work
[17:39] whether to use an orm what are the
[17:40] tradeoffs and we'll look at what are
[17:42] database migrations that we'll move on
[17:44] to business logic layer which is also
[17:46] called BL what is the role of it what
[17:48] are the different layers of a request
[17:50] cycle for example we have validation
[17:52] layer we have routing we have
[17:53] middlewares and we have handl and
[17:55] controls which all of them fall under
[17:57] presentation layer because they they
[17:59] deal with users data whether it is
[18:01] accepting users data or sending a user
[18:04] data so those are part of a presentation
[18:06] layer after that we have business logic
[18:09] layer which is the middle one which
[18:11] deals with our Core Business logic and
[18:14] after that we have the data access layer
[18:17] which deals with databases perform
[18:19] squaring or inserts or deletions and
[18:21] business logic layer uses the data
[18:23] access layer behind the scenes we'll
[18:24] look at different design principles like
[18:26] separation of concerns single
[18:28] responsibility open close dependency
[18:30] inversion what are the components of a
[18:31] business logic layer for example we have
[18:33] Services we have domain models which
[18:35] represent core entities like a user or
[18:37] an order then we have business tools
[18:40] then we have business validation logic
[18:42] we'll look at service layer design best
[18:43] practices we'll look at how to handle
[18:45] errors properly and how to propagate
[18:47] those errors from our service layer to
[18:50] our presentation layer after that we
[18:51] have caching we'll discuss what is the
[18:53] need of caching and how it differs from
[18:55] database persistence what are the
[18:57] different types of caching we have
[18:58] memory caching browser caching database
[19:00] caching and what is the need of client
[19:02] side caching and server side caching the
[19:04] different caching strategies for example
[19:06] cash aside right through right behind or
[19:09] right back read through the different
[19:11] cash eviction strategies for example lru
[19:14] lfu TTL and fifo need for cash
[19:17] invalidation like manual Cash
[19:18] invalidation Time To Live invalidation
[19:21] or event bash invalidation the different
[19:23] levels of caching level one which is in
[19:25] memory level two which is Network
[19:27] distributed and there is is the
[19:29] hierarchical caching which combines
[19:32] level one and level two caching
[19:33] strategies where frequently used data is
[19:35] stored in a fast small cach which is the
[19:38] level one cache and the less frequently
[19:40] used data is stored in a slower or large
[19:42] cach which is the level two cache we'll
[19:44] see how caching for web apps looks like
[19:46] that is caching static assets or caching
[19:48] API responses using headers we'll see
[19:50] how to cach with databases for example
[19:52] query caching like storing the results
[19:55] of heavy joints in redis and look at
[19:59] Cash hit and cash Miss ratio and how to
[20:02] optimize them after that we'll move on
[20:04] to transactional emails what are the use
[20:06] of them what are the common use cases
[20:08] the anatomy of a transactional email the
[20:10] subject the preheader the body header
[20:12] main content CTA footer and how to
[20:14] personalize with different Dynamic
[20:16] parameters then we have task queuing and
[20:18] scheduling what are the common use cases
[20:21] for example queuing might be used for
[20:23] sending emails or processing image files
[20:26] and third party API integration like
[20:28] Payment Processing or web hooks or
[20:29] offloading heavy computation like badge
[20:31] processing for example a user clicks a
[20:33] button to clear all my data so to clear
[20:36] all the users data we have to call we
[20:39] have to execute different queries for
[20:41] different tables to clear all the users
[20:43] data and that might take some time so
[20:45] instead of blocking the request we
[20:46] return the response instantly and we
[20:48] trigger a background job by pushing into
[20:50] the task Cube we'll look at scheduling
[20:52] what are the use cases for example for
[20:54] example running database backups
[20:56] recurring notifications and reminders
[20:58] data synchronization or maintenance
[21:01] related issues for example clearing logs
[21:03] or caches the different components of a
[21:06] task Q There is the producer Q consumer
[21:09] broker backend the flow of a task
[21:11] dependency for example it might be chain
[21:13] dependency or it might have parent child
[21:16] relationship we look at task groups
[21:18] executing multiple task concurrently and
[21:20] waiting for all of them to complete at
[21:21] the same time we look at how to handle
[21:23] errors and Implement retries in task use
[21:26] we'll look at task prioritization and
[21:28] and rate limiting for example giving
[21:30] importance to task like Payment
[21:31] Processing before you process task like
[21:33] sending notifications after that we'll
[21:35] move on to elastic search why do we use
[21:37] elastic search and how does it work
[21:39] behind the scenes the different
[21:41] techniques that are used for example
[21:42] inverted index term frequency and
[21:44] inverse document frequency segments and
[21:46] shards what are the use cases of elastic
[21:48] search for example providing a type
[21:50] ahead experience or log analytics or
[21:53] social media search for example full
[21:55] text search for user profiles posts
[21:57] comments we'll see how to create and
[21:59] manage indexes we'll see how to search
[22:01] and query different types of searching
[22:03] basic searching full text search
[22:04] relevance scoring we'll see how to
[22:06] optimize search performance by tweaking
[22:08] text versus keyword Fields understanding
[22:10] analyzers and boosting and pagination
[22:13] we'll take a look at some of the
[22:14] advanced search patterns for example
[22:16] filtering aggregation fuzzy search then
[22:18] we'll see how kibana works and how to
[22:20] use elastic search in a user friendly
[22:22] way and different best practices for
[22:24] example defining field mappings
[22:26] explicitly optimizing the number number
[22:28] of shards indexing data in batches and
[22:31] avoiding wild cards then we have error
[22:33] handling the different types of errors
[22:35] in our apps could be syntax errors
[22:37] runtime errors logical errors and
[22:39] different error handling strategies for
[22:41] example fail safe or fail fast graceful
[22:44] degradation or prevention of Errors
[22:46] different practices for error handling
[22:48] for example catching early not
[22:49] swallowing errors custom error types
[22:51] failing gracefully logging errors and
[22:53] using stack traces we'll look at how
[22:56] Global error handlers work we'll see how
[22:57] to appropriate handle user facing errors
[23:00] like providing friendly error messages
[23:01] and providing actionable feedbacks we'll
[23:04] see the importance of monitoring and
[23:05] logging in error handling and different
[23:08] tools like Sentry or elk stack and
[23:11] different error alerts like email based
[23:14] alerts and slack based alerts after that
[23:16] we have config management what is
[23:18] exactly config management and how does
[23:20] it help with flexibility and decouples
[23:23] environment specific settings from
[23:25] application logic and what are the use
[23:27] cases for example example different
[23:29] environments using config management
[23:31] safely managing sensitive data such as
[23:33] API Keys database passwords and private
[23:36] certificates dynamically enabling and
[23:38] disabling features without changing
[23:40] codebase what are the best practices of
[23:42] config management different types of
[23:44] configs for example static configs like
[23:46] DB credentials and API end points
[23:49] Dynamic configs like feature Flags rate
[23:51] limits and sensitive configs like
[23:53] credentials tokens secrets and different
[23:56] sources of configs for example it could
[23:58] be EnV file or Json or yaml and what are
[24:01] the differences between using
[24:02] environment variables versus command
[24:05] line Flags versus static files after
[24:07] that we have logging monitoring and
[24:09] observability a very important topic
[24:11] we'll see what are the differences
[24:12] between logging tracing monitoring and
[24:15] observability the different types of
[24:16] logging like system logging application
[24:18] access security logs the different
[24:20] levels of logs like debug info one error
[24:24] fatal and we'll see the difference
[24:26] between structured logging and un
[24:28] structure logging and the best practices
[24:30] for logging like centralized logging log
[24:33] rotation and retention contextual and
[24:35] meaningful logs and avoiding sensitive
[24:37] data like passwords and API Keys then we
[24:39] will look at monitoring different types
[24:41] of monitoring like infrastructure
[24:43] monitoring application performance
[24:44] monitoring uptime monitoring the
[24:46] different tools that are used in
[24:47] monitoring like Prometheus grafana and
[24:50] how to manage alerts and notifications
[24:52] by defining thresholds creating alerts
[24:55] and avoiding alert fatigue by only
[24:57] creating action alerts and ensuring that
[24:59] alerts are meaningful and necessary then
[25:02] we'll take a look at observability the
[25:04] three pillars of observability which are
[25:06] logs metrics and traces the best
[25:08] practices around it the security and
[25:10] compliance of log management after that
[25:12] we'll move on to graceful shutdown why
[25:14] do we need graceful shutdown and how
[25:16] does it work behind the scenes what are
[25:18] the different use cases for example you
[25:20] might need it when server restarts or or
[25:23] scaling in Cloud environments or
[25:25] microservices or long running jobs how
[25:27] it works like signal handling sigor
[25:30] signant and sill signals what are the
[25:32] different steps of graceful shutdown for
[25:34] example it starts with capturing a
[25:36] signal and then it stops accepting
[25:38] requests then it completes an inflight
[25:41] requests and then it closes external
[25:43] resources like database connections or
[25:45] any open files Etc and at last it
[25:48] terminates the app after that we'll move
[25:50] on to security the different aspects of
[25:52] security in a backend code base avoiding
[25:54] different security attacks like SQL
[25:56] injection no SQL injection xss csrf
[25:59] broken authentication insecure
[26:02] deserialization and principles of a
[26:04] secure software design for example least
[26:06] privilege defense in depth fail secure
[26:09] defaults separation of Duties security
[26:11] by Design then we'll look at the
[26:13] importance of input validation and
[26:15] sanitization and rate limits and content
[26:17] security policy course and same side
[26:20] cookie and the importance of monitoring
[26:22] events after that we have scaling and
[26:24] performance the different metrics of
[26:26] performance like response time resource
[26:28] utilization identifying bottlenecks
[26:30] caching and database optimization for
[26:33] example avoiding n plus1 query problems
[26:35] and ensuring proper use of joints and
[26:38] using lazy loading where appropriate
[26:40] then we have using database indexes to
[26:42] speed of read operations on frequent VAR
[26:45] Fields like indexing foreign keys or
[26:47] search Fields how to process data in
[26:49] batches to minimize database load and
[26:51] improve performance for large data sets
[26:53] how to avoid memory leaks like closing
[26:55] file handles database connections or
[26:57] cleaning of after a long process
[26:59] minimizing Network overhead by reducing
[27:01] payload size and using compression we'll
[27:03] look at how to do performance testing
[27:05] and profiling we look at some of the
[27:07] best practices for writing performant
[27:08] code like focusing on writing clear and
[27:11] maintainable code first without
[27:13] premature optimization and writing
[27:15] modular code to make it easier to
[27:17] optimize individual components without
[27:19] affecting the entire system ensuring
[27:21] that if a particular resources under
[27:22] load are unavailable the system degrades
[27:25] gracefully without crashing and how to
[27:27] offload non critical tasks like sending
[27:29] emails or logging to background
[27:31] processes or task use to free of
[27:33] resources for more critical operations
[27:36] then we have concurrency and parallelism
[27:38] what are the difference between
[27:39] concurrency and parallelism and how
[27:41] concurrency helps in IO bound task and
[27:43] how parallelism helps in CPU bound tasks
[27:46] then we have object storage and large
[27:47] files we'll look at some of the common
[27:49] use cases when we use object storage
[27:51] like awss 3 and how to manage large
[27:54] files with chunking and streaming and
[27:57] we'll look at multiart file uploads then
[27:59] we have realtime backend systems where
[28:01] we take a look at web sockets or servers
[28:03] and events and pubs of architecture to
[28:06] that we have testing and code quality
[28:09] here we take a look at different types
[28:10] of testing unit testing integration
[28:12] testing end to end testing functional
[28:14] testing regression testing performance
[28:16] testing load and stress testing user
[28:19] acceptance testing security testing
[28:21] we'll take a look at what is test driven
[28:23] development how to automate test in cicd
[28:25] environments how to manage code quality
[28:27] with external linting and formatting
[28:29] tools and what are the measures of code
[28:31] quality and coverage like quality
[28:33] metrics like cyclomatic complexity which
[28:36] measures complexity of a function by
[28:37] counting the number of possible paths
[28:39] through the code and we have
[28:41] maintainability index which basically
[28:43] quantifies how easy it is to maintain a
[28:45] code based on the complexity lines of
[28:48] code and other factors then we'll take a
[28:50] look at a very interesting set of
[28:51] principles which is called 12 Factor app
[28:53] after that we'll move on to open API
[28:56] standards what is the need of this
[28:58] standards and why should we stick to it
[29:00] what are the benefits of it what are the
[29:02] use cases like documentation Automation
[29:04] and the ecosystem surrounding it like
[29:06] Swagger Corden postmen and what is the
[29:09] history the Swagger to open API
[29:12] transition and what are the different
[29:13] versions that are currently active and
[29:16] what are the key concepts of open API
[29:18] documents for example there is API pass
[29:20] the request and response definition
[29:23] there is parameters there is schemas and
[29:25] what is the structure of an OPN API
[29:27] document there is metadata there is
[29:29] paths there is components there is
[29:31] security definitions and there is
[29:33] responses we'll see what are the new
[29:35] features of open API 3.0 and 3.1 what
[29:37] are the tools surrounding open API for
[29:39] example Swagger UI Cen Postman what are
[29:42] the best practices like avoiding
[29:44] duplication and sticking to standards
[29:47] we'll look at a very interesting
[29:49] development method which is API First
[29:51] Development where you define your open
[29:52] API standard or write your open API spec
[29:55] first and then you start creating the
[29:57] apis after that we'll move on to web
[29:59] hooks what are the use cases of web
[30:01] hooks by like sending notification third
[30:03] party Integrations what are the
[30:04] differences between API versus web hook
[30:06] for the same use case for example for
[30:08] API we might have to use polling which
[30:10] is client side initiated compared to web
[30:12] hooks which is pushing is server
[30:14] initiated what are the key components of
[30:17] web hooks for example the web hook URL
[30:19] event triggers payload HTTP method the
[30:21] response handling what are the best
[30:23] practices surrounding web hooks like web
[30:25] hook signature verification like using
[30:27] http PS and quick response retry logic
[30:30] logging how to test web hooks with enro
[30:32] real world use cases like STP Payment
[30:34] Processing GitHub web hook slack Discord
[30:37] TWU Etc and at last we'll take a look at
[30:40] what are some devops Concepts and
[30:42] backend engineer should be familiar with
[30:44] for example some of the Core Concepts
[30:46] like continuous integration continuous
[30:48] delivery continuous deployment the
[30:51] devops practices like infrastructure is
[30:53] code config management Version Control
[30:56] the different tools surrounding devops
[30:58] for example creating containers with
[30:59] Docker or orchestrating container with
[31:01] kubernetes and cicd pipelines and how to
[31:05] scale your service horizontal scaling
[31:07] versus vertical scaling and different
[31:10] deployment strategies like red green
[31:12] deployment rolling deployment Etc and
[31:15] that's about it this is all the concepts
[31:17] that we are going to cover in the next
[31:19] 30 or 40 videos so stay tuned
```
