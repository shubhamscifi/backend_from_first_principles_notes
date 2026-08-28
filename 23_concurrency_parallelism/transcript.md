# Transcript

Source: YouTube auto-generated captions (json3), fetched via yt-dlp.
Video: "22. Concurrency & Parallelism: IO Bound vs CPU Bound" — Sriniously — https://www.youtube.com/watch?v=bs9MEYRTA30

Format: `[m:ss] text` — raw ASR (automatic speech recognition) output, word-wrapped. No punctuation was added by the recognizer; line breaks are wrapping artifacts, not sentence breaks. Quotes used in NOTES.md are taken verbatim from this file.

Known ASR mis-transcriptions in this file (left uncorrected below, noted here once so they aren't mistaken for real terminology):
- "scheduleuler" / "shoulduler" / "shoulduling" → **scheduler** / **scheduling**
- "millconds" / "mconds" / "millisconds" → **milliseconds**
- "aait" / "aait" → **await**
- "eol" → **epoll** (Linux I/O event notification API)
- "KQ" → **kqueue** (macOS/BSD I/O event notification API)
- "strct" → **struct**
- "goin" → **goroutine**
- "dialing" (in "JSON dialing") → **marshaling** (JSON serialization)
- "casing function" → likely **await**ing function / "the async function"

---

[0:00] Every backend system that you will ever
[0:02] build all of them will have one common
[0:05] requirement which is it needs to be able
[0:08] to handle multiple things at once
[0:11] because if you have a web server an HTTP
[0:15] based web server which is what we mean
[0:17] in this context when we are saying a
[0:19] backend application if you have a web
[0:21] server which can only process one
[0:24] request which is coming from a web
[0:26] browser. If your server can only process
[0:29] one request like that coming from a user
[0:32] at a time then all the other say
[0:34] thousand users who are also trying to
[0:36] send their request they either have to
[0:38] wait or they will get an error that the
[0:41] server is busy processing one request.
[0:43] So you'll have to wait and that of
[0:46] course that is a very impossible
[0:47] situation and it will not work in a
[0:50] actual production application where we
[0:52] have thousands of users. So
[0:54] understanding how our servers and in
[0:57] turn how our operating system can do
[1:00] multiple things at once and all the
[1:03] different ways that different
[1:05] programming languages and different
[1:06] runtimes like NodeJS or Python or Rust
[1:09] or Go. The way they let you handle this
[1:12] or the way they let you express this
[1:15] requirement of yours to be able to
[1:17] handle multiple things that plays a very
[1:19] important role in forming your mental
[1:22] model while you're building your
[1:23] application. This particular video has
[1:26] nothing [music] to do with any kind of
[1:28] technique or any kind of tips or any
[1:31] kind of concrete actionable items that
[1:33] you can just watch the video and go
[1:36] ahead and implement that. But this is
[1:38] important in the sense that you can form
[1:41] a mental model about how your back end
[1:44] process your requests, process all the
[1:47] requests that are coming from your
[1:49] client and how it can perform multiple
[1:51] tasks. Having that level of
[1:53] understanding will help you debug
[1:55] things. It will help you structure your
[1:58] application a little better and will
[1:59] help you forming the bigger
[2:01] architectural decisions down the length.
[2:04] Most of us when we are learning to
[2:06] create [music] these backend systems, we
[2:08] learn from our respective programming
[2:10] languages APIs or its documentation that
[2:14] keywords like async and await. Using
[2:16] this will help us make things concurrent
[2:20] or will help us make things work
[2:22] together and using threads. They help us
[2:26] parallelize our executions. But we don't
[2:30] really understand what these keywords
[2:32] actually do behind the scenes. and how
[2:34] they actually help us on a mechanical
[2:37] level. We know that they help us and it
[2:40] works and we can go a long way without
[2:42] understanding how they work and the
[2:44] mechanics of it. But it's always good to
[2:48] understand how they work to get one step
[2:50] ahead in understanding your systems. So
[2:52] in this video what I want to do is I
[2:54] want to at least I will try to give a
[2:57] clear mental model of how things work
[3:00] from ground up starting from the root
[3:03] level to handling or interacting with
[3:06] your application code. Okay. So with
[3:08] that premise we can start. So one
[3:11] particular scenario that you can relate
[3:13] to or one particular scenario that you
[3:16] will face in your day-to-day life as a
[3:18] backend engineer is dealing with
[3:20] requests because of course that's where
[3:22] all of it starts. So let's start from
[3:24] there. We have a browser let's say a
[3:26] single client. We have a user and it is
[3:28] using Chrome to make a request to our
[3:31] server. This is our backend server and
[3:33] we have all this routing layer, service
[3:36] layer, handler layer, repository layer
[3:38] that you already know. But the gist is
[3:40] we receive a request from our client and
[3:44] we need to process it. And to process
[3:46] it, what do we mean? We need to make
[3:49] some kind of database interaction. This
[3:51] is our database. We need to make some
[3:54] kind of query, wait for the response
[3:56] while our database does its own
[3:58] execution, its own processing, and send
[4:01] the response back. That's what a typical
[4:03] API call looks like. Now, let's talk
[4:05] about this time. be sending a query to
[4:08] our database and the time [music] when
[4:09] we are waiting for our database to
[4:11] process that request. Now talking about
[4:14] this particular time on a local network
[4:17] while you are running your server in a
[4:19] local host this processing time might
[4:21] take somewhere around 1 to 2 millconds
[4:23] assuming it's a very simple database
[4:25] query and going further with that logic
[4:27] let's say we have deployed it in
[4:29] production and our database is in a
[4:31] different availability zone so this same
[4:34] query might take somewhere around 20 to
[4:37] 30 milliseconds and if our database is
[4:40] in a different region itself Then the
[4:43] same query might take somewhere around
[4:45] 90 to 100 millconds if it's a very far
[4:48] region. And now my question is while the
[4:51] server is waiting this time basically
[4:54] either [clears throat] 2 millconds or 30
[4:56] mconds or 100 millconds during this time
[4:58] what is our server doing right that is
[5:01] the question that we are trying to
[5:02] answer in this video. Now going by our
[5:05] naive approach assuming that our server
[5:08] can handle only one request at a time
[5:11] which was the premise that we
[5:12] established at the start of this video.
[5:14] So if we go by that premise if our
[5:17] server is processing synchronously which
[5:20] means line by line execution without any
[5:22] kind of concurrency then during this 2
[5:25] milliseconds or 30 mconds or 100
[5:27] millconds our server is doing nothing.
[5:30] the CPU of our server is completely
[5:33] idle. That's what we say in technical
[5:35] terms while it is waiting for our
[5:38] databases network packets to arrive.
[5:40] Right? So let's let's try to quantify
[5:43] let's try to give some numbers to this
[5:46] amount of waste that we are causing by
[5:48] keeping our server CPU idle. So a modern
[5:52] CPU, the kind of CPUs that we have
[5:53] access to today, the kind of CPUs that
[5:55] we work with today, they can execute
[5:57] around roughly speaking 3 billion
[6:00] instructions per second, which means 3
[6:04] million instructions per millisecond. So
[6:07] we are saying that our server is waiting
[6:10] and sitting idle for 100 millisecond
[6:13] straight while it is waiting for the
[6:16] response from our database. It could
[6:18] have executed 300 million instructions.
[6:22] 300 million instructions it could have
[6:25] executed but instead since we are only
[6:28] processing one request at a time how
[6:30] many instructions it ended up processing
[6:33] ended up executing zero. So this is the
[6:36] amount of waste that you'll cause by not
[6:39] making your program concurrent by not
[6:41] doing multiple things at once. Now let's
[6:44] try to quantify it even further. A
[6:46] typical mid to complex level API call it
[6:49] will involve three to five database
[6:52] queries. It might also call one to
[6:54] external services like sending emails or
[6:57] interacting with radius to get things
[7:00] from the cache or insert things into the
[7:02] cache. And each of these operation so in
[7:04] total let's say there are five
[7:06] operations involving external services
[7:09] whether it is database or email provider
[7:11] or radius. So in total the API call
[7:14] involved five different network
[7:16] operations and if we say on average if
[7:19] it spent 50 milliseconds waiting for
[7:22] each of the network's response then in
[7:25] total it spent around 250 milliseconds
[7:28] waiting for network's response basically
[7:31] or in other words we say waiting for IO
[7:34] input output all these operations
[7:36] whether we are dealing with network or
[7:38] we are dealing with files or we are
[7:41] dealing with standard input or standard
[7:43] output like input from keyboard or
[7:45] showing on display etc etc. So all these
[7:47] operations are categorized as input
[7:50] output operations. But this is only the
[7:52] time your server spent waiting for the
[7:55] responses of different different network
[7:57] calls. But your server also did some
[8:00] amount of CPU level processing, right?
[8:02] And that was only 10 milliseconds. It
[8:05] only used the CPU for 10 mconds. But for
[8:08] the rest of the 250 mconds, it just
[8:11] waited for the responses of different
[8:13] different network calls. Which means
[8:15] that your server your server's resources
[8:18] your server's hardware resources CPU and
[8:20] memory they were idle 95% of the time
[8:24] you were not using any of your
[8:26] computer's hardware 95% of the time and
[8:30] this is exactly the problem concurrency
[8:33] tries to solve while we are building our
[8:36] backend applications if you notice most
[8:38] of the times or more than half of the
[8:41] times our application our program it
[8:44] either waits for the database response
[8:47] or it waits for external API calls like
[8:50] email cache etc etc or it waits for file
[8:53] system right if it is dealing with
[8:56] temporary files or file uploading file
[8:58] downloading etc etc all these which we
[9:01] call as IO more than 70% of the time in
[9:04] a typical backend application is spent
[9:06] on IO and what is the use of concurrency
[9:10] using this mechanism called concurrency
[9:12] which means to oversimplify doing
[9:14] multiple things at once. So using this
[9:17] mechanism concurrency we are able to
[9:19] make use of our CPU or our memory to do
[9:23] additional things to do the other things
[9:26] while it is waiting for the network
[9:27] calls. So for the 70% of the time when
[9:30] it is waiting for the responses of the
[9:33] network calls we say that while we wait
[9:36] for these network calls you can use the
[9:38] CPU you can use the memory for other
[9:40] things. We'll talk about what are those
[9:42] other things but that's the problem
[9:44] concurrency tries to solve. We have one
[9:47] terminology out of the way. Now let's
[9:49] tackle the other one which is
[9:51] parallelism which is often confused with
[9:54] concurrency and for good reasons. So at
[9:56] one side we have parallelism and another
[9:58] side which is concurrency. What does
[10:00] parallelism mean? It is exactly what it
[10:02] sounds like. So we say that a program is
[10:06] parallel when it is able to execute
[10:08] multiple instructions. at the same time
[10:11] at the same moment which means that to
[10:14] achieve parallelism we need hardware
[10:16] level support. So if you say that your
[10:19] program is executing instructions
[10:21] parallelly it means it needs two CPU
[10:23] cores at least so that it can at the
[10:26] same moment execute two different
[10:28] instructions at the same time because
[10:30] one CPU core can only execute one
[10:33] instructions at one moment. That is the
[10:36] limitation that we have. It is not
[10:38] really a limitation and you will not
[10:40] really see it as a limitation once we
[10:42] are done with this video. But that's the
[10:44] constraint that we have which is your
[10:46] CPU one CPU can only execute one
[10:48] instruction at one moment of time. So to
[10:51] achieve parallelism you need hardware
[10:53] level support which means at least two
[10:54] cores of CPU to execute two different
[10:56] instructions at the same time. That's
[10:58] what we mean by parallelism. It is very
[11:00] intuitive to understand. Now concurrency
[11:02] is a little tricky. Concurrency also
[11:05] means that we are doing multiple things
[11:07] at once. But the difference is we can
[11:11] also achieve concurrency with only one
[11:14] core of CPU because concurrency is
[11:17] primarily about structuring our program.
[11:19] It is about creating our program in a
[11:22] way that we can start, pause, resume
[11:25] multiple instructions at any moment of
[11:28] time so that it feels like we are doing
[11:30] multiple things [music] even though at
[11:32] one moment of time we are only using one
[11:34] CPU core to do or to execute one
[11:37] instructions at that moment. But since
[11:39] we have structured our program or our
[11:42] operating system or our programming
[11:44] language runtime enables us with its
[11:46] feature so that we can write our
[11:48] programs in a way so that one
[11:50] instruction can start here then it can
[11:53] go to some other thing while some other
[11:55] instruction is processing and then again
[11:57] this one comes back. So so this is all
[11:59] about structure that is the difference
[12:01] between parallelism and concurrency.
[12:03] We'll talk more about this and try to
[12:06] clear as much confusion as possible. But
[12:08] that is the most simplified definitions
[12:10] [music]
[12:11] of parallelism and concurrency. So to
[12:13] express it in one way, parallelism is
[12:16] about doing multiple things at once
[12:19] while concurrency is about dealing with
[12:22] multiple things at once. Even though we
[12:24] are doing one thing at a time, but we're
[12:26] dealing with multiple things at once. If
[12:28] we want to visualize it. So let's say
[12:31] this is our timeline and these are our
[12:35] millisecond scales. This is 1. This is
[12:38] 10. This is 20, 30, 40, 50 and 60. This
[12:43] is how time passes in one direction. Now
[12:46] we have two different requests. This is
[12:49] request A and this is request B which
[12:53] let's say arrived at the same time which
[12:55] we got these two requests at the same
[12:57] time. Now this is the timeline of
[12:59] request A and this is the timeline of
[13:02] request B. So the moment request A
[13:04] arrived in our server we started
[13:06] processing it. So we did let's say some
[13:09] validation here some routing logic some
[13:12] JSON D serialization etc etc. So all of
[13:14] this requires CPU work. So for the first
[13:18] 5 milliseconds right let's say this is
[13:20] half this is 5 millconds. So up till
[13:23] here we used our CPU. So let's imagine
[13:26] for this example we have only one core
[13:28] of circuit. We used our CPU for the
[13:30] first 5 milliseconds and meanwhile
[13:33] request B was waiting and after this we
[13:36] wanted to make a database query. Of
[13:38] course most of the API calls we have to
[13:40] make some amount of database
[13:41] interaction. So after 5 seconds of
[13:43] processing we needed some response from
[13:45] our database. So till here to let's say
[13:49] we took around 40 mconds. This is the
[13:52] time that we are waiting for our
[13:53] databases response. Now after 5
[13:56] milliseconds, we don't need the CPU
[13:58] anymore. So the moment we leave the CPU
[14:01] or the moment we don't need the CPU
[14:03] anymore because we are waiting for an IO
[14:06] response a network response that's when
[14:08] our operating system scheduleuler or a
[14:10] programming language runtime whatever is
[14:12] handling thisuling it takes the request
[14:15] B and gives it the access to CPU so that
[14:18] it can start processing and it can start
[14:20] using the CPU. So from 5 millisecond
[14:23] point the request B got access to the
[14:26] CPU. So let's say it took around 15
[14:29] millisecond since it had a lot of
[14:32] processing some kind of validation some
[14:34] kind of a long recursion loop whatever.
[14:36] So it took around till 15 the CPU slice
[14:41] for 15 millconds it used the CPU and
[14:44] after 15 mconds again it also had to
[14:46] make some kind of database interaction
[14:48] then again it also started waiting for
[14:51] the IO. So it also waited till 50. This
[14:55] is the time it is waiting for the
[14:57] database to respond back. Now at 40
[15:00] milliseconds our database return the
[15:02] response for request A. But it's not
[15:05] like the moment our database responds
[15:07] back the CPU will be given instantly to
[15:10] request A. So there will be some kind of
[15:12] shoulduling logic or some kind of
[15:14] priority based logic. So up till here
[15:16] even though our database was not really
[15:18] processing but our request A did not get
[15:21] the CPU but at exactly 50 milliseconds
[15:24] point our request A gets the CPU back
[15:27] and now again it does some kind of
[15:29] processing using the CPU let's say it
[15:31] tries to filter out some values etc. Now
[15:34] it is done at this point. It just
[15:36] responds back to our client. And same
[15:38] way after request A is done with it.
[15:41] Meanwhile the request B the database
[15:43] response for request B is also returned
[15:44] and it also does some kind of processing
[15:47] and returns the respond back. Now the
[15:49] point that I want to bring your
[15:51] attention is while request A was given
[15:54] the access to CPU the request B was
[15:58] waiting. It did not get [music] any kind
[16:00] of CPU access and only after request A
[16:03] was paused or at least it was suspended
[16:06] because it was waiting for IIO. It was
[16:08] waiting for a network's response after
[16:10] that request B was given access to CPU.
[16:13] Then only it started using the CPU for
[16:15] any kind of processing. That's the only
[16:17] point that I wanted to make. Even though
[16:19] we had one core, we still did not waste
[16:22] any amount of CPU. Of course, we have
[16:24] oversimplified it with two requests. But
[16:27] at a time, our server is not just
[16:30] dealing with requests. It's also trying
[16:31] to log messages to our standard output,
[16:34] which is also an IO process, right? It
[16:37] is also trying to send telemetry data,
[16:39] which means external API calls. It is
[16:42] also trying to run background jobs,
[16:44] hundreds of different things it tries to
[16:46] do. And you can imagine this CPU access
[16:49] being divided across all these demands
[16:52] for CPU. and the requests or any kind of
[16:56] task which requires any kind of network
[16:58] response or any kind of IO response they
[17:00] just wait while the CPU just jumps
[17:03] around does the processing work and the
[17:05] moment that particular task or that
[17:07] particular job or that particular
[17:09] process whatever you want to call it the
[17:10] moment it starts requiring some kind of
[17:12] IO response it jumps from that and goes
[17:15] to some other process so this is how
[17:17] concurrency works and this is how we
[17:19] don't waste our CPU cycles now Since we
[17:23] had only one core even though both of
[17:26] these requests for a client's
[17:28] perspective both of these requests are
[17:30] currently processing right they are both
[17:32] the request B has not ended yet it's not
[17:35] it has not thrown any kind of error for
[17:37] a client's perspective from a highle
[17:39] perspective both of them are currently
[17:42] in progress that's what we say but at
[17:45] this moment of time the moment you zoom
[17:47] in the moment you look at the time slice
[17:50] at one time window only one request is
[17:53] being processed by the CPU even though
[17:55] both of them are in progress even though
[17:57] we are doing multiple things but at a
[17:59] point of time we are only doing one. So
[18:02] this is exactly the definition of
[18:04] concurrency. But if we were to imagine
[18:07] how parallelism looks like as compared
[18:09] to concurrency, then this will change.
[18:11] Request Arived, it got CPU and request B
[18:14] arrived. And now that we have two cores,
[18:16] let's imagine for the sake of the
[18:18] parallelism example. The moment request
[18:20] B arrives, since we have another core
[18:22] available, the request B also gets a CPU
[18:25] slice and it also starts processing. So
[18:27] in case of parallelism also, both of the
[18:29] requests are currently in progress. But
[18:32] the difference is at this particular
[18:34] time window we are not doing just one
[18:36] thing. We are doing both of these things
[18:38] at the same time the same time window
[18:41] and that's what parallelism looks like.
[18:43] Now coming back to the practical
[18:45] question why does it matter? Why does it
[18:48] matter for us to understand this the the
[18:51] concept of IO and the concept of CPU?
[18:54] What is IO bound and what is CPU bound?
[18:56] Why do we need to understand this?
[18:58] Because as we have already said most of
[19:01] the things that happens in a requests
[19:03] life cycle in a typical API call are
[19:06] things that are IO bound. This means
[19:08] things that are waiting for some kind of
[19:10] external resources rather than doing
[19:13] actual computation. And the only time
[19:16] that we use the CPU is when we are doing
[19:18] actual computation when we are executing
[19:21] instructions in our CPU core. rest of
[19:24] the things things like interacting with
[19:25] the database interacting with file
[19:27] system interacting with logging standard
[19:28] input standard output everything
[19:30] requires IIO which means sending the
[19:32] request waiting for the response to come
[19:34] back so we call those kinds of things IO
[19:37] bound and when we are actually doing
[19:39] computation let's say you are validating
[19:41] so you are actually going through the
[19:42] JSON bytes you're checking the values
[19:44] you're comparing stuff you're adding
[19:46] stuff while you are doing that you're
[19:48] doing actual computation you're using
[19:50] CPU cycles we call that CPU bound so
[19:52] that is the difference between IObound
[19:54] and CPUbound and most of our backend
[19:56] applications they are IO bound for IO
[19:59] bound tasks one thing which is mandatory
[20:01] is concurrence otherwise as we have
[20:04] already said it it cannot function if it
[20:06] only process one request per second
[20:08] you're wasting 95% of your resources and
[20:10] that's just not reasonable because you
[20:13] want to handle as many requests
[20:14] simultaneously as possible and while
[20:17] you're doing that you want to keep the
[20:18] CPU busy with other requests actual
[20:21] computing so it does not matter whether
[20:23] you have one CPU core or eight. The
[20:26] bottleneck is always going to be IO when
[20:28] we are dealing with backend
[20:30] applications. But there are some kind of
[20:32] workloads which we call as CPUbound. The
[20:35] things that I already mentioned like
[20:36] validations or JSON dialing etc. They
[20:39] are CPUbound but they are not as heavily
[20:42] CPU bound. You will not notice it.
[20:44] They'll mostly be finished in one or 2
[20:46] milliseconds because our CPUs are that
[20:49] fast. But some of the heavy CPUbound
[20:51] operations are things like image
[20:53] processing because in image processing
[20:54] or graphics there are a lot of matrix
[20:56] multiplication and heavy computation
[20:58] tasks which use a lot of CPU cycles.
[21:01] Same way if you are dealing with
[21:03] encryption in our authentication
[21:05] middleware we are verifying a JWT token.
[21:08] So while we are doing that we are
[21:10] dealing with encryption and very
[21:12] low-level computation that also is
[21:14] CPUbound because it uses a lot of CPU
[21:16] cycles to process or to crunch numbers.
[21:19] So for CPUbound tasks what is more
[21:22] beneficial is parallelism because you
[21:25] want to use CPU you want to finish all
[21:27] these tasks you want to finish executing
[21:29] all these instructions as fast as
[21:31] possible and parallelism using multiple
[21:34] CPU cores to finish these executions is
[21:36] always faster as compared to concurrency
[21:38] where you only use CPU for one
[21:41] instruction at a time in your backend
[21:43] system of course you need both you need
[21:45] concurrency so that you can handle your
[21:48] IO bound workloads. You can deal with
[21:50] multiple database connections. You can
[21:52] deal with external API calls. You can
[21:54] deal with file system. You can do
[21:55] logging. You can deal with background
[21:57] jobs etc. All these different IO bound
[22:00] workloads. But you also need parallelism
[22:02] so that you can do all these heavy tasks
[22:04] or any kind of computation based
[22:06] operations as fast as possible. But one
[22:08] thing to remember is most of the back
[22:10] end applications are mostly IO bound.
[22:13] they are not CPUbound unless you are
[22:15] doing some niche work of video encoding
[22:18] or encryption etc etc. Now let's talk
[22:21] about how do computers actually do
[22:23] multiple different things at once. What
[22:25] are the technical elements that come
[22:28] into play to make this possible and
[22:30] fundamentally looking there are majorly
[22:33] only two ways. First is using threads
[22:36] and second event loops. So every
[22:39] concurrency feature that you encounter
[22:41] in any of your programming languages. So
[22:43] if you work with go then it is go
[22:46] routines or if you work with javascript
[22:48] or typescript or nodejs it is asyncate
[22:51] or if you work with java it's virtual
[22:53] threads. All of these concurrency
[22:56] primitives that we are aware of in all
[22:58] our programming languages that we work
[23:00] with on our day-to-day basis. All of
[23:02] them build on these two mechanisms
[23:04] mostly. It's not like they use threads
[23:07] directly but the primitives that have
[23:10] been built they are either built on top
[23:13] of threads or the concept of event
[23:15] loops. We'll talk about what these two
[23:17] mean. That's what it all boils down to.
[23:18] So let's talk about threads first. So to
[23:21] simplify thread can be considered as an
[23:25] independent piece of execution by your
[23:28] operating system. We are not talking in
[23:29] the context of programming languages
[23:31] yet. But thread is a feature that is
[23:34] given by your operating system to run a
[23:37] single and independent piece of
[23:39] execution in your CPU obviously. So when
[23:42] you create a thread or uh a piece of
[23:44] logic, a piece of program which will be
[23:47] run independently on top of your
[23:49] operating system, your operating system
[23:51] allocates or it creates or it assigns a
[23:54] couple of things. First is stack. And
[23:57] what do we use the stack for? For
[23:59] keeping track of our function calls. For
[24:01] example, if it starts with a main
[24:03] function, then main function called
[24:06] another function like get users, we'll
[24:09] keep pushing different function calls
[24:11] which was called after which in the
[24:13] order into the stack. Same way we also
[24:16] keep our local variables. If we have a
[24:18] function, let's say we have a main
[24:20] function and here we say let a equals to
[24:24] 3, then this variable that we created,
[24:27] this variable that we assigned, the
[24:29] memory for this will be inside our stack
[24:32] and apart from stack OS also creates an
[24:35] instruction pointer and what is the use
[24:37] of instruction pointer to keep track of
[24:40] where exactly we are in our execution
[24:43] workflow in the code. So it keeps a
[24:45] pointer to that so that it can come back
[24:47] to it after the context switch. Now one
[24:49] critical property, one behavior of
[24:52] threads and it is an important property
[24:54] because this is where it differs from
[24:56] other models of concurrency like event
[24:59] loop and all which is the the the piece
[25:01] of logic also called as a scheduleuler
[25:04] which decides if we have multiple
[25:06] threads let's say 1 2 3 which thread
[25:10] stops which thread starts and which
[25:12] thread blocks resumes all these things
[25:14] is decided by a scheduleuler and the
[25:17] important property is this scheduleuler
[25:18] is controlled by our operating system.
[25:20] That is an important property because in
[25:22] the later part we'll discuss how a
[25:24] certain programming language runtimes
[25:26] they also have a scheduleuler on top of
[25:29] our operating system scheduleuler to
[25:31] make things more efficient to make
[25:32] things more lightweight. But
[25:33] traditionally speaking threads are
[25:36] scheduled using a scheduleuler which is
[25:37] controlled by our operating system. So
[25:39] what does the scheduleuler actually do?
[25:41] It gives each of the thread a time or a
[25:44] time slice for doing what? for some
[25:47] amount of processing using our CPU. So
[25:49] each thread is given a time slice for a
[25:52] particular amount of CPU processing
[25:54] capability and usually it's in
[25:56] milliseconds. It might be less also but
[25:58] we measure it in terms of milliseconds
[26:00] and let's say if it assigns somewhere
[26:03] like 2 millconds to each thread preigned
[26:06] then after 2 milliseconds the
[26:08] scheduleuler will go ahead and pause
[26:10] this particular thread. It will save the
[26:12] state of it like what was the last
[26:14] instruction that it was trying to
[26:16] execute. It will save that information
[26:18] and it will switch to another thread to
[26:20] start processing that and after another
[26:23] 2 millconds it will switch to thread 3.
[26:25] So that's how the basic schedule
[26:27] shoulder algorithm works. We will not go
[26:29] into operating system should schedule
[26:31] shoulder algorithms and all. It's it's a
[26:33] huge topic. People have written books
[26:34] about it. If you are interested more to
[26:37] learn about threads and operating system
[26:39] shoulduling and everything then you can
[26:41] read a book. One of the most popular
[26:43] books is this one operating system three
[26:47] easy pieces. A very good book to give
[26:49] you that that intuition that
[26:50] understanding of how our operating
[26:52] systems actually work. Then you can make
[26:55] more sense of all these abstractions of
[26:57] our programming language concurrency.
[26:58] But anyway that's optional. That's your
[27:01] choice if you want to go down that path.
[27:03] And another thing is this type of
[27:05] shoulduling after a given time the
[27:08] shoulduler pausing a thread and starting
[27:10] the execution of another thread. This is
[27:12] called preemptive shoulduling because
[27:14] threads or executions are preempted or
[27:18] stopped before they're finished whether
[27:20] they like it or not. It's not in their
[27:22] control. So coming back to our IO
[27:24] problem when a thread let's say it it
[27:28] performs a blocking operation. What do
[27:30] we mean by blocking operation? which
[27:32] means any kind of operation any kind of
[27:34] activity where the CPU cannot do
[27:36] anything right the CPU is useless which
[27:39] is any kind of input output operation or
[27:42] any kind of operation which deals with
[27:44] devices for example we've already talked
[27:46] about things like logging or network
[27:49] calls which is basically dealing with
[27:51] your network card dealing with packets
[27:53] TCP HTTP and all these things same goes
[27:57] on database calls database call is also
[28:00] kind of a network call only But no it
[28:02] can be considered as a major category.
[28:04] So all these things we already know are
[28:06] blocking calls or IO calls where CPU is
[28:09] useless. CPU cannot do anything. CPU can
[28:11] only do raw processing, crunching
[28:13] numbers, crunching information, all
[28:14] these things. So whenever a thread
[28:17] encounters any kind of blocking
[28:19] operation, it goes ahead and it tells
[28:21] your operating system that I have
[28:23] encountered an a blocking operation, an
[28:25] IO operation. So I cannot really do
[28:27] anything until that completes. So what
[28:29] your operating system does it marks that
[28:32] particular thread let's say in this case
[28:33] it is thread number one so it marks that
[28:36] as blocked as in it cannot be processed
[28:39] by CPU at the moment and it switches to
[28:42] a different thread is thread number two
[28:44] and when the IO of thread number one
[28:46] completes let's say it was a database
[28:48] query if the database comes back with a
[28:50] response then this becomes runnable
[28:53] again it's not like it will instantly
[28:55] the moment we get the response it will
[28:57] again get the CPU processing capability
[29:00] but it will be put in a state some state
[29:03] so that the scheduleuler can pick it up
[29:06] again when it gets the opportunity
[29:08] another important property of threads
[29:10] which I should also mention is if we
[29:13] have two processes I don't think we
[29:15] talked about processes yet let's say we
[29:18] have process one and process two so
[29:20] every time you run your program it can
[29:23] only run as a process as a process of
[29:26] your operating system So if you have two
[29:28] process even though they are from the
[29:30] same program or the same code if you
[29:32] have two processes then the thread from
[29:35] process one is isolated from a thread
[29:38] from process two right it makes sense
[29:40] because of security reasons because of
[29:42] memory corruption reasons and they
[29:44] cannot see each other's memory. That is
[29:46] a very important point to remember. But
[29:49] if we have two threads let's say in
[29:51] process one these are the processes and
[29:54] these are threads let's say. But if we
[29:56] have a thread two for process one, then
[29:59] these people can share memory. All
[30:02] right. And what do we mean by memory in
[30:04] the first place? Memory like the heap or
[30:07] global variables in your program or
[30:10] anything that gets allocated
[30:12] dynamically. The interesting thing here
[30:14] is if thread one allocates let's say a
[30:18] an object or a strct if you're dealing
[30:20] with Go or an object if you are dealing
[30:22] with JavaScript. If thread one allocates
[30:24] an object or a strct in the heap or in
[30:27] memory then thread two can also access
[30:31] that particular object using a pointer
[30:34] using the address of that object. Okay.
[30:36] Another important feature of threads.
[30:38] Two threads can access the memory of
[30:41] each other as long as they are in the
[30:44] same process. This particular memory
[30:46] sharing this is very powerful because
[30:48] threads two different threads they can
[30:50] communicate by simply reading and
[30:52] writing to the same memory place or the
[30:55] same data structure or the same variable
[30:57] whatever data structure that we are
[30:59] talking about it can be a map it can be
[31:00] a particular variable global variable or
[31:02] any kind of storage. So the
[31:05] communication happens through shared
[31:07] memory and since all of this happens
[31:10] through pointers because they know the
[31:13] exact address of that particular
[31:15] variable that particular map in the
[31:17] memory there is no kind of copy no kind
[31:20] of serialization anything that's why the
[31:24] access the thread access is also pretty
[31:26] fast but this particular property of
[31:30] threads and the fact that threads
[31:32] communicate by sharing the memory This
[31:34] can become very dangerous and we'll
[31:36] discuss that part the dangerous part in
[31:38] the later part of this video. But the
[31:40] point here is if you have multiple CPU
[31:43] cores you have let's say two CPU cores
[31:46] then multiple threads thread 1 and
[31:49] thread 2 they can actually execute in
[31:52] parallel at the same time window. Let's
[31:54] say 0 to 50 millisecond. Both of these
[31:58] threads can run in two different CPU
[32:00] cores at the same time. We're not
[32:02] talking about concurrency. We are
[32:03] talking about parallelism now. Same way
[32:05] if you have four cores then four threads
[32:08] can run in parallel. And as you have
[32:10] already discussed using this kind of
[32:12] parallelism truly can speed up any kind
[32:14] of CPU bound work that your program is
[32:18] trying to perform. But one discussion
[32:20] that always happens when we are talking
[32:22] about thread is the cost or also called
[32:25] as an overhead of using threads. What
[32:28] kind of overheads that we're talking
[32:29] about? The first one is memory. As we
[32:31] have already discussed, each thread
[32:34] whenever our operating system creates a
[32:36] new thread, it's also creating a new
[32:38] stack for that thread for pushing
[32:41] function calls, variables and all these
[32:43] things. And this particular stack size
[32:46] on an operating system like Linux, it
[32:49] can be somewhere around 8 mgabytes. Even
[32:52] though most of the memory in this 8
[32:54] mgabytes is just virtual memory, the
[32:57] actual physical space is not assigned
[33:00] until it is needed. So that feature is
[33:03] there. That feature is provided by the
[33:04] operating system. But it still comes
[33:06] with some megabytes of memory the actual
[33:09] physical space. So even if you are
[33:11] talking about kilobytes of space for
[33:13] stack, let's say your programming
[33:15] language or your framework, it creates a
[33:17] new thread for each request it gets.
[33:20] Even though no kind of framework does
[33:22] that but assuming it deals with HTTP
[33:26] requests that way using a new thread so
[33:28] that they can work concurrently and
[33:30] sometimes they can also work parallelly.
[33:32] So if you get 10,000 requests during a
[33:35] traffic spike, which means 10,000
[33:38] threads, 10,000 native operating system
[33:41] threads and assuming each one has around
[33:43] like 500 KB or even 1 MB, we're talking
[33:46] about 10,000 and more than around 8 or 9
[33:49] GB of memory just to deal with HTTP
[33:51] requests. Your server also needs memory
[33:53] for a lot of different kinds of tasks,
[33:55] hundreds of different kinds of tasks.
[33:57] they will quickly run out of memory and
[33:59] your program is eventually going to
[34:01] crash or your server might also
[34:03] eventually going to crash. So this thing
[34:05] is already clear that thread is very
[34:07] memory heavy because of the requirement
[34:09] that each thread comes with a cost of
[34:12] creating a particular stack of some
[34:14] kilobytes or some megabytes. Second kind
[34:17] of overhead is the creation overhead. So
[34:19] every time we want to create a thread,
[34:22] every time our programming language or
[34:23] our framework wants to create a thread,
[34:25] it has to make a system call to our
[34:28] operating system kernel. And once the
[34:30] kernel receives this system call, it
[34:33] does a couple of things. things like
[34:35] setting up the stack as you already
[34:36] discussed, allocating different data
[34:38] structures that it needs to internally
[34:41] manage this particular thread, things
[34:43] like instruction pointers. Then at last
[34:45] adding it to the scheduleuler to
[34:47] schedule it, pause it and block it etc
[34:50] etc in different different phases. Now
[34:52] all these things can take somewhere from
[34:54] a few microconds to a few milliseconds.
[34:57] Now that's that does not sound like a
[34:59] lot of time in terms of human perception
[35:01] but when we are talking about function
[35:03] calls we are talking about running our
[35:05] programs this this is a major overhead
[35:08] this can be a major cause of latency
[35:10] that's about the creation overhead of
[35:12] threads. Then the last one which is the
[35:14] most important one and the major cause
[35:17] of latency most of the times is the
[35:19] context switch. So imagining we have
[35:22] three threads going on and we have a
[35:24] scheduleuler here. So every time our
[35:26] schedule shoulder wants to switch from
[35:28] thread one to thread two or thread two
[35:30] to thread three or thread two to thread
[35:32] one or thread three to thread two
[35:34] whatever any kind of switch from one
[35:36] thread to another. First thing it has to
[35:38] save the current threads CPU registers.
[35:42] Then it also has to update all kind of
[35:45] bookkeeping to keep track of the state.
[35:48] Then it has to select the next set that
[35:51] it wants to run. then fetch all the
[35:54] saved registers of that thread, the
[35:56] thread that it wants to run currently
[35:58] and the bookkeeping, the state
[36:00] management, all that. So restore and all
[36:03] these things can take somewhere around 1
[36:05] to 10 microconds in our modern hardware
[36:08] at least. So if we have four cores of
[36:11] CPUs and you have around 100 threads, so
[36:15] this scheduleuler, our operating system
[36:17] scheduleuler has to constantly juggle
[36:18] between them like and constantly switch
[36:20] between them. And we are talking about
[36:22] microsconds and milliseconds of context
[36:24] switching time for each switch depending
[36:27] on where is your data whether it is CPU
[36:29] cache or not. And if we are talking
[36:31] about thousand threads then this context
[36:34] switch time can go beyond milliseconds
[36:36] and milliseconds of time. And the
[36:38] context switch time is primarily very
[36:41] unproductive. We are not really doing
[36:43] anything. It's just a maintenance work.
[36:45] It's just work that needs to happen
[36:47] before the actual work happens, the
[36:49] actual processing happens. So all these
[36:51] milliseconds and milliseconds of CPU
[36:54] time that you are wasting on context
[36:55] switch can be spent on actual programs
[36:58] processing and making the program faster
[37:01] and this is one of those reasons threads
[37:03] per request at least this kind of model
[37:06] has always struggled in terms of high
[37:09] concurrency high concurrency
[37:11] requirements. Now the second method that
[37:13] our operating system has to do multiple
[37:16] things at once. The first one that we
[37:18] discussed was threading using threads to
[37:20] do multiple things at once. The second
[37:22] one is the event loop model. Now the
[37:24] number one difference that we can see in
[37:26] the event loop model at least is instead
[37:29] of having multiple threads to do
[37:31] multiple things at once. In the event
[37:33] loop model we usually have one thread
[37:35] and that one thread and using this
[37:39] mechanism of waiting and using callbacks
[37:41] and all these thing that we'll discuss.
[37:43] It does all these multiple things but it
[37:45] does not solely depend on the number of
[37:48] threads to do multiple things at once.
[37:50] So usually we have only one thread and
[37:53] the key differentiation here is the the
[37:56] number one thing that we have to keep in
[37:57] mind is we can never block the event
[38:01] loop and what do we mean by not blocking
[38:03] the event loop. So when a particular
[38:06] task let's say the request A it needs to
[38:08] do some kind of database query. So this
[38:10] request a instead of blocking and
[38:13] waiting for the response of the database
[38:15] it says that okay I want the result of
[38:18] this database it says that to the
[38:20] program to the event loop using the
[38:22] primitives of your language mostly it's
[38:24] using the async syntax it says that okay
[38:26] I want the result of this particular
[38:29] database query from this function and it
[38:31] says when we finally get the response
[38:34] back from our database then only resume
[38:37] my functionality until then I am handing
[38:39] of the control of CPU execution so that
[38:42] you can run other things. The moment it
[38:44] does that it is pushed into a queue. Now
[38:47] event loop has multiple cues and
[38:49] multiple algorithms priorities and all
[38:51] these things that is a completely
[38:52] different topic of discussion but you
[38:54] can imagine it as a simple queue. So the
[38:56] moment some kind of IO happens using the
[38:59] event loop mechanism the task hands over
[39:02] the control back to the event loop and
[39:04] it pauses until the IO is complete. So
[39:06] the event loop keeps track of all these
[39:09] tasks that are currently waiting for any
[39:12] kind of CPU processing but they are
[39:14] blocked because of some kind of IO
[39:16] operation. To support this functionality
[39:18] the programming languages cannot
[39:19] themselves implement this. The operating
[39:21] system has to support this. So in Linux
[39:25] we use something called eol provided by
[39:28] the Linux operating system. Same way for
[39:30] Mac OS operating system we use something
[39:32] like KQ. So all these things that are
[39:34] provided by our operating system they
[39:37] make event loop possible to to make
[39:39] concurrency easy basically and using
[39:41] these things the event loop can monitor
[39:44] all these thousand different connections
[39:46] at the same time in a loop. So every
[39:49] time the iteration of a loop runs it
[39:51] checks whether the IO operation is
[39:54] complete or not. If it is complete then
[39:56] it puts that task back into the queue
[39:58] depending on the priority of course and
[40:00] it resumes its functionality resumes by
[40:02] giving it more CPU processing time. So
[40:05] on every loop iteration check for IO
[40:08] operation completion then run call back
[40:11] then back to the loop. This is how the
[40:13] event loop works in a very
[40:15] oversimplified way. And because of this
[40:17] setup, because of this singlethreaded
[40:19] call back and loop based setup of our
[40:22] event loop architecture, we can have a
[40:24] lot of efficiency. When it comes to
[40:26] IObound problems, you have to remember
[40:29] that when it comes to CPUbound problem,
[40:31] the more the number of threads, the
[40:33] faster our program is going to execute.
[40:36] But when it comes to IO bound problems,
[40:38] it does not matter how many threads that
[40:40] you have. In fact, the more number of
[40:42] threads, the more amount of context
[40:44] switching it happens. and eventually
[40:46] your program becomes slower. So for
[40:48] concurrent workloads as we have already
[40:50] discussed and for IO bound workloads
[40:53] event loop works better. Event loop is
[40:56] more efficient as compared to the
[40:58] threading model. Threading based
[41:00] concurrency. No kind of context
[41:01] switching happens here because you only
[41:03] have single thread. There is no multiple
[41:05] megabytes and gigabytes of stack memory
[41:08] because you only have single thread. So
[41:10] a lot of problems related to memory and
[41:12] latency and context switching comes down
[41:14] because of the fact that we are only
[41:16] using single thread for performing our
[41:18] event loop. But what is the trade-off?
[41:20] The trade-off is you can never block the
[41:23] event loop. For example, if your code in
[41:25] your programming language, if you do
[41:27] something which is CPU intensive or
[41:30] CPUbound task which takes let's say 100
[41:33] milliseconds or more. So during this
[41:35] time your event loop completely stops.
[41:38] It cannot do anything. it just waits for
[41:41] that particular task to finish. That's
[41:43] why in an event loop based architecture
[41:46] in an event loop based concurrency
[41:48] handling mechanism our priority is
[41:50] always to not block our event loop ever.
[41:54] Anyway coming back. So our priority when
[41:57] we are dealing with event loop based
[41:59] architecture our callbacks whatever we
[42:01] execute after IO or the CPU processing
[42:04] part they have to be fast and usually
[42:06] talking realistically in a most of our
[42:09] backend applications in SAS backend
[42:11] applications. We do not really have any
[42:13] kind of task which takes like 100
[42:15] millconds and any kind of tasks which
[42:18] are this amount of CPU bound. mostly
[42:21] only if you are dealing with animations
[42:23] and images, video rendering or ML
[42:27] workloads all these things then only you
[42:29] take this much time but in a typical
[42:31] backend SAS workload the latency is
[42:34] always because of IObound stuff and this
[42:37] is the reason because of this limitation
[42:40] because of this constraint of event loop
[42:42] based architecture any language which
[42:44] uses event loop for example JavaScript
[42:47] they make use of these callbacks
[42:49] promises
[42:50] and async weight all these primitives
[42:53] all these primitives are basically
[42:55] syntactic sugars all these convenient
[42:57] functions so that you have the right
[43:00] mental model of how your program is
[43:02] going to work you do not write any kind
[43:05] of blocking operation so that you get in
[43:07] the way of your event loop so all these
[43:09] primitives that is provided to us by
[43:11] JavaScript and it can be the same for
[43:13] other programming languages also asynch
[43:15] primitives they they just help you to to
[43:18] to to give up your control at particular
[43:21] IO bound operations at particular points
[43:24] for example the moment you start a
[43:25] database query you write await right or
[43:28] the moment you make some kind of API
[43:30] call you write await and the moment you
[43:32] write await you're saying that okay I'm
[43:34] giving up control of my CPU slice or my
[43:37] processing so that when this particular
[43:39] network operation is complete I will be
[43:41] given back the CPU processing capability
[43:44] so that I can finish this particular
[43:45] function. So these are all syntactic
[43:47] sugars or syntactic convenient functions
[43:50] so that it is easy for you to deal with
[43:52] the event loop. Let's understand how in
[43:55] the context of a back end in the context
[43:57] of a backend dealing with different
[43:59] different requests at the same time and
[44:02] doing different IO operations like
[44:03] database operations works in different
[44:05] different concurrency models. how it
[44:07] works in a threading model, how it works
[44:09] in the event loop model and how it works
[44:12] with languages like Go which uses a
[44:14] different kind of setup which we'll
[44:16] discuss. So this is how it works with
[44:18] the first kind of setup which is the
[44:20] threading model. We use multiple threads
[44:23] to do multiple things at once. So
[44:25] imagine we are dealing with two
[44:26] requests. One is request A and one is
[44:29] request B. The first thing that happens
[44:31] is our back end receives a request which
[44:34] is request A. And the first thing that
[44:36] you do after receiving a request is we
[44:38] parse whatever the JSON body or whatever
[44:41] the query parameters that are being sent
[44:43] in that particular request and which is
[44:45] a CPU operation because it deals with
[44:47] parsing bytes and loading it to memory
[44:49] and all these things. Okay, so this is
[44:51] pretty much straightforward. Then what
[44:53] happens after we are done with all the
[44:55] parsing and all the validation etc etc
[44:57] we want to make a database call and this
[44:59] is what our query looks like. Select
[45:00] star from users. This particular handler
[45:03] deals with returning all the users from
[45:05] our database and sending it back to the
[45:07] client sending back to the front and for
[45:10] that we want to run this particular
[45:12] database query which is select star from
[45:14] users. Now to go a little deeper into
[45:17] how this particular query works in
[45:19] phases. In the first phase, we establish
[45:22] a TCP connection with the database or if
[45:24] we have a pool, we get a connection from
[45:26] the pool and use that connection to send
[45:28] some bytes. The information that you
[45:30] want to receive this particular query,
[45:32] we send it over to our database. We have
[45:34] a database which our back end talks to
[45:36] and we send this query to our database.
[45:38] Now after we send it, we have a socket
[45:40] using which we are communicating with
[45:42] our database and we use that socket for
[45:44] the read operation or basically we are
[45:46] waiting for any kind of response from
[45:48] our database using this function read on
[45:50] our database socket which is a blocking
[45:53] operation which is an IO operation the
[45:55] kind of operation that we've been
[45:56] discussing for so long any kind of
[45:58] operation which our CPU does not have
[46:00] any power over or it it it does not have
[46:03] the capacity to do anything in that
[46:05] situation because it mostly depends on
[46:07] external things. So in this case this is
[46:09] one of those function which is IObound.
[46:11] So we have to wait for the response from
[46:14] our database and the moment it happens
[46:16] as we have already discussed that the
[46:18] moment our thread blocks in a threading
[46:21] model based concurrency the moment our
[46:22] thread blocks the task tells our
[46:25] operating systemuler that since this
[46:27] thread one is blocked we have to switch
[46:29] to a different thread. Since we are
[46:31] trying to do multiple things at once the
[46:33] moment something blocks because of IO we
[46:35] have to switch to a different task. So
[46:37] while we are dealing with request A, our
[46:39] back end also receives request number B.
[46:41] So we switch to request B and we start
[46:43] executing that. And the same thing we
[46:45] do, we get the request, we do the
[46:47] routing, we do the body parsing, load it
[46:50] into the memory, load it into a strct or
[46:51] object or whatever your programming
[46:53] language provides and then we do the
[46:55] validation transformation whatever we
[46:57] want and then we want to do a database
[46:59] query. Now this time we want to fetch
[47:01] all the orders from our system and
[47:03] return it to our front end. So same
[47:05] thing we establish a connection to our
[47:07] database and we send this particular
[47:09] query in the form of bytes to our
[47:11] database in using a TCP connection. Then
[47:14] on the same connection socket we call
[47:17] read and we wait for the response. Then
[47:20] again this is an IO block operation.
[47:22] This is an IO bound operation and our
[47:23] CPU cannot do anything. So again this
[47:26] task tells the scheduleuler that we are
[47:28] blocked. So we have to switch to a
[47:30] different thread and then our OS
[47:32] scheduleuler checks that if we have a
[47:35] another thread which is thread number
[47:37] three. So in this case if you are
[47:39] creating a new thread per request or if
[47:42] you have a another thread available then
[47:44] it will switch to thread three and will
[47:46] do the same kind of thing again. If
[47:48] there are no threads then it will just
[47:49] wait and block everything until one of
[47:52] these IO operations are complete. One of
[47:54] these database responses are received
[47:56] back. The moment we receive some kind of
[47:59] network packets from our network card,
[48:01] then OS goes ahead. Our OS schedule
[48:03] should scheduleuler whichever is dealing
[48:04] with all this pausing resuming of task
[48:07] and threads. It goes ahead and wakes up
[48:09] thread one that okay uh we have received
[48:11] our response back. You can start
[48:13] executing the rest of the logic that you
[48:15] have which is a CPU operation. So at
[48:17] this point the database has returned the
[48:19] response. Now it continues the remaining
[48:23] of the functionality which is like
[48:24] process the query results. It receives
[48:26] some kind of bytes from the database. It
[48:28] takes that bytes and it reads it, parses
[48:31] it and loads it into some kind of memory
[48:33] which is a native data structure of that
[48:35] programming language. So if you're
[48:37] dealing with JavaScript, it might load
[48:39] it into objects or an array of objects.
[48:42] In Python, it might load it into a
[48:44] dictionary. In Go, it might load it into
[48:46] a strct. So that's what we do. Serialize
[48:48] it into our own data structure so that
[48:50] we can read it in the process phase.
[48:52] Then we take that our own data structure
[48:55] our own something like strruct object
[48:57] dictionary whatever we have whatever
[48:59] programming language that we have then
[49:00] we take that and we serialize it into a
[49:02] JSON since we have to send it over the
[49:05] network we have to make a network call
[49:07] an HTTP call we have to serialize into
[49:09] JSON assuming that's what you're using
[49:11] for your serialization standard after
[49:13] that we send the response back and this
[49:15] particular thread which was executing
[49:17] request A this goes back to the pool of
[49:20] threads that we have if If we try to
[49:22] imagine it as a code, let's say we are
[49:24] using Python as our programming
[49:26] language. Then this is what it would
[49:27] look like. We have a function which
[49:29] called handle request. It is the handler
[49:31] which deals with this particular
[49:32] endpoint. And here we make a database
[49:35] query. We want to fetch a single user
[49:37] from our database. So we are seeing
[49:39] select star from users where ID is this
[49:41] as a parameter. We are passing the ID of
[49:43] the user. And the moment we do this,
[49:45] this becomes a IO operation or a network
[49:48] call. So at this point our thread blocks
[49:51] right assuming that we are doing a
[49:53] threading based execution. It is not
[49:55] async aait based execution that which
[49:57] you might be more familiar with. So this
[49:59] is a threading model. So we don't use
[50:01] any kind of async aait or the event loop
[50:03] based architecture. So the moment we do
[50:05] it our thread blocks whichever thread
[50:07] was executing this particular function
[50:09] it blocks and switches over to another
[50:11] thread if that exists or it waits for
[50:14] the response back from our database. And
[50:16] the moment it gets the response back
[50:18] from our database gets the CPU
[50:20] processing time again and it starts
[50:22] executing and returns the response back
[50:24] to whatever the parent function is. So
[50:26] this blocking operation at this point if
[50:28] we take a look while we are reading the
[50:30] code as a human it looks like okay this
[50:33] executes and then this executes and
[50:35] since it all happens in microconds or
[50:37] milliseconds it looks like okay we are
[50:39] just going from line by line it's all
[50:41] sequential but the blocking operation is
[50:43] not visible to us. the the the the
[50:46] switch between different threads that is
[50:48] not visible to us but it is happening
[50:50] behind the scenes. So this is how a
[50:52] threading model based multiple request
[50:54] handling works. Now let's look at how an
[50:57] event loop based multiple request
[50:59] handling would look like. So first we
[51:01] have request a the similar kind of setup
[51:03] that we had with threading. There is not
[51:06] much of difference when it comes to the
[51:09] sequence of operation that happened or
[51:11] the result that we got using threading
[51:14] and kind of results that we'll get while
[51:16] using event loop. There is not much of a
[51:18] difference there but the difference lies
[51:21] in the pausing the blocking and the
[51:24] resuming of operations and how efficient
[51:26] it is. So first we get the request
[51:29] number a and as usually we will parse
[51:31] that particular request for any kind of
[51:33] body query parameter etc etc so that we
[51:35] understand what exactly the client wants
[51:38] from us. Then we start our database
[51:41] query. So same kind of setup we
[51:43] establish a connection with our database
[51:45] using TCP connection. We send all those
[51:47] bytes and we register a call back. Now
[51:50] this is how it it differentiates. We'll
[51:53] look at the code of how this looks like
[51:55] in a bit. But what we are saying in an
[51:57] event loop based architecture at the
[51:59] point of where we are giving up control
[52:02] back to our operating system saying that
[52:04] okay this operation is now waiting for
[52:07] an IO response that is the reason I'm
[52:09] giving up control so that you can
[52:11] execute more tasks while I am waiting
[52:14] for IO using a CPU processing and that
[52:17] it does by registering a call back. So
[52:19] it says so something like db.query query
[52:23] it runs this and it also passes a
[52:25] function a piece of logic and we call
[52:28] this a call back which means once the
[52:31] result of bitquery returns we want to
[52:34] run this piece of function that's why we
[52:36] are calling it as a call back okay
[52:39] that's how the event loop based
[52:40] architecture works it all works on top
[52:43] of call back sludge okay now the moment
[52:45] it does that it it returns and what do
[52:48] we mean by return it's not like we will
[52:50] return the response of that HTTP request
[52:52] no it basically switches to another task
[52:56] while we were parsing request A let's
[52:59] imagine request B also arrives so the
[53:01] moment request A pauses for IO the
[53:04] moment request A hands over the control
[53:07] of CPU processing because of the IO
[53:10] blocking we pick up request B as in the
[53:12] event loop picks up request B okay now
[53:14] it does the same thing it passes the
[53:16] HTTP request it makes a different
[53:18] database query with the TCP connection
[53:20] and It establishes or it registers a
[53:23] different call back a different piece of
[53:25] logic that it wants to run for request B
[53:27] and again it switches. Now while this is
[53:30] happening how does it check that whether
[53:33] the database response of request A is
[53:36] completed or not. That's why we call it
[53:37] as a loop. So you can imagine a loop is
[53:40] running. In each iteration it checks
[53:42] whether the IO of A is completed or not
[53:45] whether the IO of B is completed or not.
[53:47] So each iteration of that loop you can
[53:49] imagine it as a infinite loop and it
[53:52] keeps running the loop keeps running
[53:53] that's why we call it as an event loop
[53:55] and with each iteration it checks
[53:57] whether the IO operations are complete
[53:59] or not the ones for which we have
[54:01] registered our call backs for which we
[54:04] have a particular piece of function that
[54:05] we want to run when that particular IO
[54:08] response is back and how does it monitor
[54:11] this how does it wait for all these IO
[54:13] responses how does it know whether they
[54:15] are complete or not using OS OS level
[54:17] functions as we have already mentioned
[54:19] for Linux it's using eole for Mac OS
[54:22] it's using KQ and something for Windows
[54:24] right and using these it becomes very
[54:27] efficient to check for all these IO
[54:29] responses in each iteration so let's say
[54:32] after a couple of iterations of event
[54:33] loop while it is doing other things like
[54:35] logging things to a standard output or
[54:37] doing some kind of email sending etc etc
[54:39] in a couple of iterations it saw that
[54:41] the DB response of request B has been
[54:44] completed okay so what happens the eole
[54:47] connection monitoring it returns it
[54:49] returns and it says that socket B is now
[54:52] readable. So the database socket from
[54:54] which we were expecting bytes back some
[54:57] kind of response back now it is
[54:59] readable. So the moment we do that the
[55:01] call back that it had registered the
[55:03] piece of function that it had said that
[55:05] after the database query returns the
[55:08] response for request B we want to run
[55:10] this piece of logic the one that we had
[55:12] registered now it starts running that
[55:14] using event loop and it does all the
[55:17] different kind of processing loading
[55:19] data into the data structure as we did
[55:21] in our setting model and returns the
[55:23] result back to the client after doing
[55:25] the JSON serialization etc all the
[55:28] boiler plate stuff after that the
[55:30] database response for request A also
[55:32] comes back and we run the call back for
[55:34] request A and we send it back as a
[55:36] response back to our browser. Now, now
[55:38] it all looks kind of the same. The only
[55:41] difference is instead of pausing the
[55:43] thread and resuming the operation from
[55:46] the instruction that we're running at
[55:48] that particular point of time before
[55:50] pausing. The way we pause and unpause in
[55:54] an event loop based architecture is
[55:55] using callbacks. And when we use
[55:57] threading model use make use of
[55:59] operating systems native data structures
[56:02] operating system native instruction
[56:03] pointers all these heavy data structures
[56:05] to resume our operation. But in an event
[56:08] loop based architecture use callbacks to
[56:10] resume our operation back. Now if you
[56:13] try to see the code of how an event loop
[56:16] based concurrency looks like this is a
[56:18] JavaScript code where we are using event
[56:21] loop to perform concurrency or basically
[56:23] dealing with multiple requests at once.
[56:25] So this is what it looks like before ES6
[56:28] JavaScript version. This is how we used
[56:31] to do concurrency the upper part where
[56:34] we have a function we are receiving the
[56:36] request and the function to send
[56:38] response back some kind of abstraction
[56:41] over request of JSON. So we are calling
[56:44] this function which is our database
[56:45] driver which has the database connection
[56:47] this TCB connection handling logic. So
[56:49] this is our query select star from users
[56:51] and we want to fetch a particular user
[56:53] ID which we are receiving in our
[56:54] request. Now in the third parameter as
[56:56] you can see we are passing a function an
[56:59] anonymous function and we are saying
[57:00] that after this particular piece of
[57:03] logic runs this particular IO response
[57:07] is received right so after our event
[57:09] loop receives the response back from our
[57:11] database the result of that is going to
[57:14] be available in this function if there
[57:16] are some errors it will be in the first
[57:18] parameter and the result is going to be
[57:21] available in the second parameter and we
[57:23] can use that value in this particular
[57:24] particular call back. So this is what we
[57:26] mean by call back. A particular piece of
[57:29] logic that we provide beforehand to our
[57:32] event loop. So that the moment this
[57:34] particular piece of logic returns some
[57:37] response, we run this function. So once
[57:39] we get the user, we send it back to our
[57:41] client using this send response function
[57:43] using these parameters. Right? This is
[57:45] what it used to look like. Now with
[57:48] modern JavaScript after ES6, this is
[57:50] what it looks like using async commit.
[57:52] So we have the similar function and we
[57:54] run this database query and we pass the
[57:57] user id but there are no callbacks.
[57:59] Okay, we are just using two more
[58:01] keywords. One is async, the second one
[58:03] is await. This async await based syntax
[58:07] is just a syntactic sugar on top of
[58:09] callback. So I don't want to go too deep
[58:12] into the JavaScript ecosystem. But the
[58:14] the problem with this kind of setup the
[58:17] call back based setup the reason we came
[58:19] up with this async aait based syntax is
[58:21] let's imagine you want to do another
[58:23] database query and another API call
[58:26] after you get the response from this
[58:27] particular database. So in the call back
[58:29] you have to write another database query
[58:32] right select star from orders or
[58:34] whatever then for that again you have to
[58:36] pass a call back and if you have let's
[58:38] say five or six of these async
[58:40] operations six of these IO bound
[58:42] operations and for each of those you'll
[58:44] have to pass a call back so after a
[58:46] point it will start looking like this
[58:48] okay there are more and more nested
[58:50] functions inside each of these and that
[58:53] continued for a long time before we came
[58:55] up with this async. So previously we
[58:57] used to have these kinds of functions
[58:59] where we had a lot of these nested
[59:01] callbacks. So to prevent that to make it
[59:04] more readable they came up with this
[59:06] async await based syntax which is just a
[59:08] syntactic sugar and by that I mean the
[59:11] moment you write await whatever comes
[59:14] after that at least in the context of
[59:16] this function I don't mean in the
[59:17] context of the whole program for this
[59:19] function the moment you write await
[59:22] whatever comes after that until the
[59:24] completion of this function until the
[59:26] last line of the function that you can
[59:28] imagine is being passed as a call back
[59:31] to this IO blocking operation. So this
[59:34] is same as writing this but when we
[59:37] write like this we can do multiple IO
[59:39] blocking operation and we won't have any
[59:41] nested call backs. The idea is the same.
[59:43] The moment you write await you hand over
[59:45] your control to the event loop saying
[59:47] that until we get the response back from
[59:50] our database you can do other stuff and
[59:52] the moment you get a response back you
[59:54] can continue from this point. Okay. And
[59:56] your event loop handles all that using a
[59:58] single thread. There are no context
[60:00] switching and no expensive stack memory
[60:04] allocating by your operating system. So
[60:06] everything happens in a very efficient
[60:08] manner and a very lightweight manner.
[60:11] That's why event loop is considered more
[60:13] efficient than the threading model as
[60:17] long as we are talking about IO bound
[60:19] operations. We are not talking about
[60:20] CPUbound operations. For CPUbound
[60:22] operations, threading will always be
[60:24] faster than event loop. Next, let's take
[60:26] a look at another interesting
[60:29] concurrency model which is not exactly
[60:32] threading and not event loop. Also, it
[60:35] uses something else. We can consider it
[60:38] as a virtual thread. And we call it
[60:41] virtual thread and not thread because
[60:44] when we say thread, it is a an operation
[60:47] an entity which is managed natively by
[60:50] your operating system. It is not
[60:52] something that your programming language
[60:54] or your programming runtime handles. The
[60:56] facility is managed by your operating
[60:58] system which we already know is
[61:00] considered heavy because there is a lot
[61:02] of overhead related to memory creating
[61:05] and switching. So, Go uses a different
[61:08] approach which we consider as a virtual
[61:10] thread. But you will not see this term
[61:13] being used when you're working with Go
[61:15] or when you're reading documentation of
[61:17] Go or anywhere. They don't call it
[61:19] virtual thread. they call it a go
[61:21] routine. Okay. So the conceptually they
[61:24] can be considered as a virtual thread
[61:26] but they are called go routines and the
[61:28] moment you start a go program it it runs
[61:31] as a go routine and that go routine the
[61:34] main go routine can also create other go
[61:36] routines while it is running. Okay. So
[61:38] that's how the go programming language
[61:40] works. We'll not go too deep into go in
[61:43] this video. We'll just focus on the
[61:44] concurrency model of how go concurrency
[61:47] works. So one interesting thing with Go
[61:50] is as a backend language when you are
[61:53] using Go the standard library Go creates
[61:56] a new Go routine which is a virtual
[61:58] thread for each request and in the start
[62:02] of this video at least when we were
[62:03] talking about the threading model we
[62:05] discussed that create if you create a
[62:08] separate thread for each of the requests
[62:10] that you're receiving then you might run
[62:12] out of memory because each thread comes
[62:14] with some megabytes of overhead and
[62:16] eventually if to create like let's say
[62:19] 10,000 threads or 20,000 threads
[62:21] eventually you'll run out of memory
[62:22] because threads are very expensive but
[62:24] if you take a look at go's code the
[62:28] standard libraries code the source code
[62:30] of the go programming language then
[62:32] there is this function which is the
[62:33] serve function this is the function
[62:35] which basically accepts all the incoming
[62:38] connections listens for new connections
[62:40] and it creates a new goin for each new
[62:44] HTTP request that it receives and it
[62:46] assigns a handle handler a particular
[62:48] handler that you had configured
[62:50] beforehand while writing code and it
[62:52] assigns that handler to deal with that
[62:54] request. So if you go to this line at
[62:56] the end you can see that it is creating
[62:59] a new go routine in go programming
[63:01] language you can use this keyword called
[63:03] go to create a new go routine or create
[63:05] a new virtual thread and whatever
[63:07] function that you pass after writing
[63:09] this keyword that will run as a new
[63:12] virtual thread or as a new go routine.
[63:15] So go programming language by default it
[63:18] creates a new go routine for each
[63:20] request it receives. We are talking in
[63:22] the context of back end now. So imagine
[63:24] this scenario we have two requests
[63:27] request A and B and first we receive
[63:30] request A it created a new go routine
[63:32] our programming language runtime and
[63:35] then we got request B it created another
[63:38] go routine. Okay now we do the same kind
[63:40] of stuff. We parse the request we do
[63:43] validation transformation. We load it
[63:45] into memory by d serializing into a
[63:47] strct and all those stuff. Then we get
[63:49] into the database stuff. Same we do the
[63:52] TCP connection stuff. We convert our SQL
[63:55] query into bytes. We send those bytes
[63:56] and wait for network. Now the moment
[63:59] that happens, we know that this is a IO
[64:01] block operation. Right? Same for go
[64:04] routine 2 also. We do all this stuff and
[64:06] the moment we run the database query,
[64:08] this is an IO block operation. The
[64:10] moment it happens the go runtime
[64:13] scheduleuler we'll talk about what this
[64:15] is we're not talking about OS shoulduler
[64:17] it's not anuler which is provided by our
[64:20] operating system it is go runtime's own
[64:23] scheduleuler it pauses this particular
[64:25] go routine the same way our osuler our
[64:28] operating system scheduleuler pauses a
[64:30] particular thread switches the context
[64:32] goes to the next thread and start
[64:34] executing the go runtime shoulduler does
[64:37] something similar but instead of dealing
[64:39] with actual ual operating system level
[64:41] threads. It deals with go routines which
[64:43] are kind of a virtual thread which only
[64:46] exist in the context of go runtime.
[64:48] Okay. Now same thing happens the moment
[64:50] some kind of IO operation starts and we
[64:53] start waiting for the response the go
[64:56] schedule shoulduler it pauses that
[64:58] function and it moves on to some other
[65:00] go routine right the go routine two
[65:02] maybe or go routin 3 if there are
[65:04] thousand go routines because for each
[65:07] request we are spinning up a new go
[65:08] routine we may be switching into any of
[65:11] those thousand go routines that does not
[65:13] matter okay now let's talk a little bit
[65:15] about the go runtime shoulduler how does
[65:18] it network. If you remember the
[65:20] threading model, which you should
[65:21] because we literally talked about it 10
[65:23] minutes back, it is exactly the same
[65:26] which happened on this layer, the
[65:28] operating system level threads which we
[65:30] only had a limited amount of for good
[65:32] reasons because threads are expensive.
[65:35] They come with a lot of overhead
[65:36] overhead like creating overhead,
[65:38] switching overhead and the memory
[65:41] overhead of maintaining all the stacks.
[65:43] So we already know this model of
[65:45] execution creating and using different
[65:48] operating system level threads to do
[65:51] multiple things and it usually relates
[65:53] to how many CPU cores that you have
[65:55] because in one CPU core only one thread
[65:58] can execute at a time. Okay, it is not
[66:00] necessary that the number of threads are
[66:03] directly related to the number of CPU
[66:05] cores that you have. So even if you have
[66:08] one CPU core, you can have four threads
[66:09] but at a time only one thread will be
[66:12] executing in your CPU. We already know
[66:14] this layer of execution how threads
[66:17] work, how the context switch happens,
[66:19] how threads are created, a new stack is
[66:21] allocated, the instruction pointer is
[66:24] created and the data structures are
[66:26] created to maintain the state of the
[66:28] thread and all these things. Right? This
[66:30] layer now comes another layer, the go
[66:32] routines layer or the go runtime
[66:35] scheduleuler. Now this is not related to
[66:38] our operating system. This is something
[66:40] which comes with the Go programming
[66:42] language. This is embedded. Now this is
[66:44] where the magic happens and this is why
[66:47] Go is such an efficient language when it
[66:50] comes to both CPU and IO. Even though it
[66:53] is not using an event loop based
[66:54] architecture but because of this Go
[66:56] runtime scheduleuler based architecture,
[66:59] it manages IO operations so efficiently.
[67:02] So this is how it works. For each
[67:03] operating system thread there is a flag
[67:06] that you can set while starting a go
[67:08] program which is go max which means how
[67:12] many threads that you want to create by
[67:14] default how many CPU cores you have that
[67:16] many threads are created right so let's
[67:18] imagine you have four CPU cores and four
[67:21] operating system threads are created now
[67:23] you're capped at four threads for your
[67:26] go program that's the first fact and
[67:28] these are those four threads m1 m2 m3
[67:31] and m4 now for each time you create a
[67:34] new go routine the go runtime shoulduler
[67:36] it assigns that particular go routine or
[67:39] it pushes that particular go routine
[67:41] into one of these cues. So each
[67:44] operating system thread you can imagine
[67:46] it as a queue and depending on some
[67:49] algorithm your go runtimeul it pushes go
[67:52] routines into these cues. So one
[67:54] operating system thread will be dealing
[67:56] with multiple go routines at once. So
[67:59] instead of dealing or instead of
[68:01] creating, pausing, switching all these
[68:03] things on operating system level
[68:05] threads, now you're dealing with go
[68:07] routines. You're still doing the
[68:09] resuming operation, the switching
[68:10] operation and the memory thing, all
[68:12] those things. But now it's much more
[68:14] lightweight because the go runtime is
[68:17] handling it. And when you actually
[68:19] switch from one go to other, it is
[68:21] usually just a pointer switch, which
[68:24] means you just take the pointer and you
[68:26] point it to something else. Okay? And
[68:28] that thing is pretty lightweight. So for
[68:31] that reason at a time we can spin up
[68:33] like thousands and millions of go
[68:35] routines depending of course you'll run
[68:37] out of memory at some point but compared
[68:40] to the number of threads that you can
[68:42] create the operating system level
[68:44] threads you can create 100 times more go
[68:47] routines because the mapping happens
[68:49] like this. So going back to our earlier
[68:52] example, let's say there are two
[68:53] requests, two HTTP requests and since we
[68:56] create a new go routine and this is the
[68:58] reason the go HTTP package creates a new
[69:01] go routine for each request because go
[69:03] routines are so lightweight that we do
[69:06] not care. We can afford to create a new
[69:08] go routine for each request. So if G1 is
[69:11] blocked for some kind of IO operation,
[69:13] for any kind of database operation, the
[69:15] M1 thread, the M1 OS level thread, now
[69:18] the execution of course happens on the
[69:20] OS level thread, which means at a single
[69:23] point of time, the OS level thread M1
[69:26] takes one of these go routines and it
[69:28] runs it. The moment G1 blocks, go routin
[69:30] one blocks, it pauses G1, which means
[69:33] the go runtime pauses G1 and M1 starts
[69:36] running G2 now. Okay. And if we take a
[69:38] look at the code of how a particular go
[69:41] handler would look like. This is what it
[69:42] looks like. We have a function here and
[69:45] it takes the request returns a response
[69:47] and this is the database query. We are
[69:48] running this function DB.query. This is
[69:50] our query. Select star from users where
[69:52] ID equal to this. We are passing the
[69:53] user ID in the second parameter. And the
[69:55] moment we do this this particular go
[69:58] routine whatever go routine that was
[70:00] executing this function it pauses and
[70:02] the go scheduleuler picks up another go
[70:04] routine. Maybe it's another request or
[70:06] maybe it's a logging operation or
[70:08] whatever and it starts executing that
[70:10] and when this response comes back this
[70:13] particular go routin which was paused
[70:15] because of this IO operation now it
[70:18] starts executing again and it sends a
[70:20] response back to the client. Now, okay.
[70:22] So, the distinction, the primary
[70:24] distinction here is the virtual thread
[70:26] method is kind of the same as the
[70:29] threading model, but we are dealing with
[70:32] another layer of abstraction. Instead of
[70:34] operating system leveler, we are using
[70:36] the go scheduleuler. Instead of
[70:38] operating system threads, we are using
[70:40] the virtual threads also called as go
[70:42] routines. And that is the reason it is
[70:44] so lightweight. Another thing that
[70:46] causes a lot of confusion at least in
[70:48] the event loop model is how does the
[70:50] async await keyword works because in
[70:52] different different programming
[70:53] languages like Python, JavaScript, Rust
[70:55] and all that. So let me talk a little
[70:57] bit about that. Consider this particular
[70:59] function. We have a function here which
[71:01] is fetch user data and the parameter is
[71:04] a user ID. We take that user ID. We run
[71:07] the first query, the database query
[71:09] which is to get the user DB.get user. We
[71:11] pass the user ID and we await that which
[71:13] means this is a blocking operation and
[71:16] by writing await in front of this
[71:18] function we are saying that we are
[71:20] giving up the processing to our event
[71:22] loop until this is completed and all
[71:25] this should be put into a call back
[71:27] function which will only run after we
[71:30] get the response back from this
[71:31] function. Okay. Now the moment we get
[71:33] the response back from this function
[71:35] this call back all the code after this
[71:37] line this starts executing again we have
[71:40] a database call here. So we hand over
[71:43] our control back to the event loop and
[71:45] we start waiting for the response of
[71:47] this and this will be put into a call
[71:49] back which will only get executed after
[71:51] we get the response back from this
[71:52] function and after we get the response
[71:54] back from this function we take the
[71:56] result and return it back. So this is
[71:58] what it means from all the discussions
[72:00] that we have done so far. To make it a
[72:03] little more technical how our
[72:05] programming language deals with it, you
[72:07] can imagine it as a state machine. So
[72:10] the same function we can convert it into
[72:12] this function. Now the signature is the
[72:15] same. We have a function the name is
[72:16] fetch user data and the parameter is a
[72:18] user ID. So we can imagine an async
[72:21] function as a state machine which
[72:23] interacts with the event loop. Let's say
[72:26] for user ID while running this function
[72:28] we passed user ID as 1 2 3 and we start
[72:31] executing. In the first step our state
[72:33] is zero. We are initializing a variable
[72:36] called state and while starting out it
[72:38] is zero. And we also have two more
[72:40] variables to store the users and also to
[72:43] store orders. Then we define another
[72:46] function inside this function and which
[72:48] we will keep returning again and again.
[72:50] And since in JavaScript functions are a
[72:52] first class citizens you can return
[72:54] functions from other functions. So we
[72:56] define this function which is called
[72:58] step and we return that after defining.
[73:01] Now when this function runs what happens
[73:03] we have a switch statement here and
[73:05] depending on which state we are in we
[73:08] run that particular state. Okay. So by
[73:10] default in the first execution run the
[73:13] value is zero. So in case zero the
[73:15] moment we enter the execution we make it
[73:18] as state one. Okay we increment the
[73:21] value of state to one. And this is where
[73:23] the IO blocking operation comes. We call
[73:26] this database function and we pass it
[73:29] the parameter. And in the then statement
[73:31] which is the call back part. We are
[73:33] assigning whatever results come back
[73:35] from the database query and we are
[73:37] assigning it to user since we are trying
[73:39] to fetch the user in the first place.
[73:41] And we go to the next step. And since
[73:43] this is a state machine kind of setup
[73:45] and the caller when it runs this
[73:47] function so during this state transition
[73:50] so in the first await the moment we
[73:52] write the first await keyword we are
[73:54] running this part the first state which
[73:56] is the state equals to zero and after
[74:00] this completes we hand over the
[74:02] transition part when this part completes
[74:04] and before this part starts the state
[74:07] machine execution one starts during this
[74:09] time our event loop is free is not
[74:11] executing this function function. Of
[74:13] course, it is executing other racing
[74:15] functions or other racing functions, but
[74:17] it is not executing this function. And
[74:19] after we get the result of database,
[74:21] after we get the user back, we
[74:22] transition into into state machine
[74:25] execution one. Then again, we do it the
[74:28] value two, we call this async function
[74:30] in the call back. We assign the result
[74:33] to orders variable and when we
[74:36] transition into the next state and after
[74:38] the event loop pauses and then the
[74:40] result of this returns and we go to the
[74:43] execution two and finally we return user
[74:46] and orders. So you can imagine this is
[74:49] kind of how your programming language
[74:51] runtime executing async functions as a
[74:54] state machine. It goes from one state to
[74:58] another every time we use an await
[75:00] keyword. If you understand the state
[75:02] machine kind of setup, a couple of
[75:04] things that become clear is one why can
[75:07] we only use await inside async
[75:10] functions. Why? Because this function
[75:13] the moment you write async in front of
[75:15] that function that has to be transformed
[75:17] into a state machine. That's why if a
[75:20] function is not marked as async you
[75:22] cannot use the await keyword. Both of
[75:24] them work together as a state machine.
[75:26] Second, why blocking the event loop is
[75:29] so bad? Because if you block the event
[75:32] loop, which means that state machine
[75:34] will never get to go to the next state,
[75:36] it cannot go from state zero to state
[75:38] one, from state one to state two. So
[75:40] it's important that we never block the
[75:43] event loop. Right? Of course, you don't
[75:45] have to internalize all these things.
[75:47] You don't have to understand deeply all
[75:49] these things. How your programming
[75:50] language runtime converts async
[75:52] functions into state machines. How all
[75:54] these concurrency primitives works
[75:56] behind the scenes. But it it it helps if
[75:59] you do understand it. And like any
[76:01] system concurrency also comes with its
[76:04] own set of problems. And most of the
[76:07] time all the different kinds of
[76:09] problems, different categories of
[76:10] problems that are caused due to
[76:13] concurrency is because of this single
[76:15] reason which is shared state or shared
[76:18] memory. To understand a few of these
[76:20] problems, let's take this very simple
[76:22] example which is a counter example. And
[76:25] what we are trying to do, we have two
[76:27] different threads and they are trying to
[76:30] update a variable which is this counter
[76:33] variable which starts with the value of
[76:35] zero and they try to update this
[76:38] variable at the same time or
[76:39] simultaneously in a concurrent way. Now
[76:42] to take a variable and increment its
[76:44] value with one a thread has to perform
[76:48] three different operations. First, it
[76:50] has to read the current value of the
[76:52] counter into a register into a CPU
[76:55] register. Before it can perform any kind
[76:57] of operation, it has to read the current
[76:58] value. Then once it has read the value
[77:02] of the counter into the register, it
[77:04] needs to add one. Now the value of that
[77:07] register becomes one. Once that is done,
[77:09] finally it can take the value of this
[77:12] register which is one and write it back
[77:14] to the counter variable which is this
[77:16] one. So to increment the value with one,
[77:20] it has to perform three different
[77:21] operations. Now imagine this kind of
[77:24] scenario where two different threads are
[77:27] trying to increment the value at the
[77:29] same time. And this is a timeline. So
[77:31] you can imagine it as millisecond 1, 2,
[77:35] 3 or second 1, second 2, second or any
[77:37] kind of time unit as you want. So at
[77:39] millisecond 1, f a started first as a
[77:42] step one read the value of this counter
[77:45] variable into the memory which is the
[77:47] value of zero. And at the same time at
[77:49] millisecond 2 before thread A could even
[77:52] increment its value in its register
[77:55] thread B read the value of the counter
[77:58] variable into the memory which is the
[78:00] value of zero. And at millisecond 3
[78:02] thread A incremented its own resistors
[78:05] value one. And at millisecond 4, thread
[78:08] B did the same thing. It increased the
[78:10] it added one to the register value. Then
[78:13] finally at millisecond 5, thread A wrote
[78:16] the value of one into the counter
[78:18] variable. So now the value of counter
[78:21] variable is 1 at millisecond 5. Now at
[78:24] last at millisecond 6 the last operation
[78:27] that happens is thread B after it has
[78:30] increased the value of its own register
[78:33] it takes that value which is value one
[78:36] and it writes it back to the counter
[78:38] variable. So ideally since both of these
[78:41] threads are working on this single
[78:43] variable and they are trying to
[78:45] increment its value. Ideally after
[78:48] running all these operations we should
[78:50] expect the value of two for the counter
[78:52] variable. But because these two threads
[78:55] are interacting or trying to increment
[78:58] the value of a single shared variable
[79:01] and their operations are intertwined in
[79:04] different different milliseconds. we get
[79:06] the final value of one. And this problem
[79:09] is called a lost update problem which
[79:11] happens when two different threads try
[79:14] to operate or try to work on a single
[79:17] shared variable. And because of this the
[79:20] increment of one of the thread was
[79:22] completely lost. This is what we call as
[79:24] a race condition. And at this point you
[79:26] might say that if I use a programming
[79:29] language like JavaScript which has a
[79:32] single thread and I use async aait so I
[79:36] should not worry about the problem of
[79:38] race condition or any other problem
[79:40] which happens due to concurrency. Right.
[79:42] Unfortunately in async await based setup
[79:46] for example this code where what we are
[79:48] doing we have a variable which is the
[79:50] variable of balance and with the initial
[79:52] value of 100 and we have a function
[79:54] which called withdraw which takes the
[79:56] parameter of amount. First here what we
[79:59] check we check if the value of balance
[80:02] is greater than or equal to amount is
[80:05] the parameter that we are passed and
[80:08] balance is the global variable. If yes,
[80:10] then we call this function which is
[80:12] process withdrawal which maybe executes
[80:14] a database query. That's why we have to
[80:16] write await. This is an async function.
[80:18] And finally, after this is done, we take
[80:20] the global variable and we subtract the
[80:23] value amount from our balance because we
[80:26] withdrew that amount from our global
[80:28] balance. Okay, this is how it works. So
[80:31] imagine we called the withdraw function
[80:33] twice in some location in our program.
[80:36] And when we do that, we can imagine a
[80:38] situation like this. So we have our
[80:40] balance variable. So we are just trying
[80:42] to visualize whatever function that we
[80:45] just saw in our JavaScript using async
[80:47] of it. Okay. So this is the execution of
[80:50] the first withdraw function call and
[80:52] this is the execution of the second
[80:54] withdraw function call. We pass the
[80:56] amount 100 in both of these and now we
[80:58] can track how they execute. So in both
[81:00] of these instances let's say this
[81:02] started executing first since this is a
[81:04] concurrent setup this started executing
[81:07] first and the first thing that we do is
[81:09] we compare and what do we compare? We
[81:11] compare the amount with the balance to
[81:14] check if we have the balance to perform
[81:17] the withdraw then we allow it. So we
[81:19] checked if 100 is either greater or
[81:22] equal to 100 which is true because 100
[81:24] equals to 100 and we come inside and
[81:26] here we have to perform an async
[81:28] function and because of that we started
[81:31] executing this async function and the
[81:33] and the moment we do that we have to
[81:35] take the control and give it back to our
[81:37] event loop because that's how event loop
[81:39] based architecture works. Okay. And here
[81:41] at this point we give up control and the
[81:44] moment we give up control the second
[81:46] function started executing. We can
[81:47] imagine and here we again compared the
[81:50] value which is if 100 is greater than or
[81:54] equals to 100. So true and we came
[81:56] inside again we started with this async
[81:58] function and gave the control back and
[82:00] the moment we gave the control back we
[82:03] came back to this function because this
[82:04] is how concurrent setups work. Every
[82:07] time you call await, you give up control
[82:09] of your CPU so that your program can go
[82:13] and execute something else while you are
[82:15] waiting for your casing function to
[82:17] finish or your database call to finish.
[82:20] So when we come here, this was
[82:22] successful and we update the value of
[82:24] balance 100 minus 100 and the balance is
[82:27] now zero. After we are done with this,
[82:29] we come back to this. By this time, the
[82:31] database has responded back. Now at this
[82:33] line by the time we start executing this
[82:36] the value of balance is already zero and
[82:40] since this check that we made if we had
[82:42] done this check after the value of
[82:44] balance became zero this would not have
[82:47] been true we would not have entered into
[82:50] this function and since this check
[82:52] happened in between this execution now
[82:54] we are in this situation what happens by
[82:57] the time we start executing this line
[82:59] which is the balance deduction line here
[83:01] the value of balance balance is already
[83:03] zero because we ran this and now the
[83:06] value of balance is 0. So now what
[83:08] happens instead of 100 - 100 it becomes
[83:10] 0 - 100. So the value of balance is now
[83:13] minus 100 which is an inappropriate
[83:16] value which is not a valid value for
[83:19] this function. So even if you use a
[83:22] single threaded async awaitbased setup
[83:25] you are still not free from race
[83:28] conditions because this kind of
[83:30] situations can also happen. So what is
[83:32] the solution? How do we prevent race
[83:34] conditions? This is again one of those
[83:36] topics which can go very deep and you
[83:39] can read more about different different
[83:40] race condition prevention mechanisms
[83:43] that we have available in the operating
[83:44] system book. But some of the most famous
[83:46] ones that I will just give a brief about
[83:49] is first locks or mutexes. So this is
[83:53] how it works. Imagining we are using
[83:55] Python as our programming language and
[83:57] we are using this library called
[83:59] threading to use the locking mechanism.
[84:02] So we have a function which is the
[84:03] increment function that we are just
[84:05] talking about and before we start
[84:07] executing or before we actually perform
[84:10] this operation the write operation what
[84:13] we do we acquire a lock which means that
[84:15] this particular statement whatever is
[84:18] inside this this is also called as
[84:20] mutual exclusion in technical language.
[84:23] So this area while we have this lock
[84:26] only one thread can enter into this
[84:28] area. The moment one thread acquires a
[84:30] lock and goes inside all the other
[84:33] threads which are called to execute the
[84:35] same function they have to wait to get
[84:37] the lock and they will only get the lock
[84:39] after this first function is done with
[84:41] it. So with this kind of setup we can
[84:43] avoid race condition to certain extent.
[84:46] There are also other techniques, other
[84:48] mechanisms using which we can avoid race
[84:50] conditions etc etc. Like in in Go
[84:52] programming language especially there is
[84:54] a primitive called channels where
[84:57] instead of depending on a particular
[85:00] global variable or depending on a shared
[85:02] variable where uh different go routines
[85:05] or different threads virtual threads
[85:06] whatever you want to call different
[85:08] independent executions can update that
[85:11] particular variable. what you do these
[85:13] different threads these different go
[85:15] routines they pass messages and only one
[85:19] particular go routine updates the value
[85:21] of that variable. So channels are
[85:23] another modern solution to the problem
[85:26] of race conditions. So over the time a
[85:29] lot of people have come up with a lot of
[85:31] solutions for all the different problems
[85:33] related to concurrency. But this video
[85:36] is not about the the technicalities of
[85:39] dealing with concurrency and the
[85:40] problems that come with it. Is mostly to
[85:43] wrap our head around one single concept
[85:46] which is what is IO bound and what is
[85:48] CPUbound. That's the only goal of this
[85:51] video. It does not matter whether you
[85:52] understand all these threads, logs,
[85:54] concurrency etc or not. As long as you
[85:57] understand the concept of IO bound and
[85:58] CPUbound, this video has been
[86:00] successful. Okay. Now let's summarize
[86:03] everything that we discussed in this
[86:05] video. For any kind of IO bound
[86:07] workloads which requires a high amount
[86:10] of concurrency things like web servers,
[86:12] API gateways, services that make a lot
[86:14] of API calls to other services, all
[86:16] these things. These kinds of primitives
[86:18] prove a lot more efficient as compared
[86:20] to the threading model which is like
[86:22] things like async aait or go routines
[86:25] which is the virtual threads for go
[86:27] runtime and also if you're using Java
[86:30] Java also has virtual threads in the
[86:32] modern versions of it. Same way for
[86:34] CPUbound workloads which means any kind
[86:37] of numbers processing or string
[86:39] manipulation, image manipulation, video
[86:42] manipulation, any kind of core
[86:44] processing, crunching numbers, crunching
[86:46] bytes into the memory, out of the memory
[86:48] or any kind of processing that you can
[86:50] imagine which happens in our CPU which
[86:52] is performed by the CPU that is called
[86:55] CPUbound workloads and in those cases
[86:58] threads with parallelism is more
[87:00] efficient as compared to our event loop
[87:02] based architecture. So all in all,
[87:05] concurrency lets your program stay
[87:08] productive to not waste CPU cycles while
[87:11] it is waiting for any kind of IO. IO in
[87:14] the sense any kind of work which is not
[87:17] handled by the CPU. It can be
[87:18] interacting with your network card to
[87:21] send and receive packets to interact
[87:23] with your input output standard input
[87:25] output or making any kind of external
[87:28] API calls dealing with databases. All
[87:30] these things these are called IO or
[87:32] input output and parallelism. It lets
[87:35] you use multiple CPU cores to do
[87:38] multiple things at the same moment of
[87:41] time. And most of the backend work that
[87:43] you will see it will lean heavier on the
[87:46] concurrency side not on the parallelism
[87:48] side. But again
[87:51] there are cases where you might need
[87:53] both or you might need parallelism more
[87:55] than you need concurrency. But as long
[87:57] as you understand the difference between
[87:59] them you should be able to make the
[88:01] right decision. You should be able to
[88:02] choose the right tools for your use