# Transcript — 19. Graceful Shutdown

Source: YouTube auto-generated captions (json3), fetched via yt-dlp. Timestamps are `[m:ss]`.

## ASR quirks / corrections (noted once here, not re-annotated inline)

- **"radius" → Redis.** The presenter says "radius connection" / "radius connections" when describing the background job queue's datastore. The on-screen code (`server.go`) shows the job server is stopped via `s.Job.Stop()`; the job library logs itself as `asynq` (see below), which is a Redis-backed task queue, confirming "radius" = **Redis**, not an actual "RADIUS" auth protocol.
- **"async Q" / "asyncq" → asynq.** The terminal logs literally print `asynq: pid=... INFO: ...` — this is the Go background-job library **asynq**, misheard/mistranscribed as "async Q" or "async" in the captions.
- **"sig" = "signal" throughout** — e.g. "SIGTERM" is spoken as "sig term" (signal + terminate), "SIGKILL" as "sig kill" (signal + kill), "SIGINT" as "sig int" (signal + interrupt). Captions sometimes render these as "sik term", "s term", "sdum signal", "sig turn" — all mean **SIGTERM**.
- One line is genuinely truncated/garbled by ASR: "...these are the commands you can say one is for termination one is for cl..." — the presenter is very likely enumerating SIGTERM ("termination") and SIGKILL ("kill"), but the caption clips the second word to "cl". Left as-is (not fixed inside quotes) per quote discipline; treat "cl" as a mis-transcription of "kill".
- **Repo/demo context** (read directly off the screen, not spoken): the demo project is a Go backend called **"tasker"**, path `~/p/P/tasker/apps/backend`, git branch `main`, shell prompt shows the presenter's handle **"sriniously"** (matches the channel name "Sriniously"). It's run with the **Task** build tool (`task run`, defined in `Taskfile.yml`), and the repo has a `nixpacks.toml` (Nixpacks build config, commonly used with Railway-style deploys).
- The whiteboard tool used throughout is **Excalidraw** (excalidraw.com, visible in the browser tab/toolbar).
- **"nodej" → Node.js.** Near the very end (~35:33) the caption renders "can be nodej can be go" — this is an ASR mis-segmentation of "**Node.js**", one of the four frameworks/languages named alongside Go, Rust, and Python.

---

[0:00] Let's picture a very realistic scenario.
[0:03] You're in the middle of processing a
[0:05] critical payment transaction and
[0:07] suddenly your server needs to restart
[0:11] for a deployment. Someone pushed
[0:14] something to the production environment
[0:17] and your server needs to deploy itself.
[0:20] And of course, we have uh techniques
[0:23] like zero downtime deployment etc. which
[0:26] makes sure that our existing server does
[0:30] not go down before our new server, the
[0:32] server with our new code comes up and is
[0:36] ready to receive traffic. Those
[0:38] mechanisms are there. But at some point
[0:42] when our new server is ready to go
[0:44] online, is ready to receive traffic, our
[0:47] old server has to shut down. It has to
[0:50] stop receiving traffic and the
[0:52] transition will happen to the new
[0:54] server. During that moment we are
[0:57] talking about that part that critical
[0:59] moment and you are in the middle of a
[1:02] transaction. Let's say you are in the
[1:04] middle of a e-commerce transaction you
[1:06] are buying something from Amazon or
[1:07] Flipkart and Amazon server or Flipkart
[1:09] server needs to restart for some kind of
[1:13] deployment. Now the question is what
[1:15] exactly happens to that payment and does
[1:18] it get lost in the digital world or does
[1:23] the customer you do you get charged
[1:25] twice because of some kind of race
[1:28] condition. All these scenarios you have
[1:31] to think about as a backend engineer and
[1:34] this is not a new problem. This problem
[1:37] has been around since the start of
[1:39] servers and backends. And of course we
[1:41] already have a solution and that
[1:43] solution is called graceful shutdown and
[1:47] it is exactly as the name sounds. We
[1:50] want to stop our server gracefully. We
[1:54] don't want to stop abruptly suddenly.
[1:56] That is the whole idea and of course
[1:58] there are some surrounding concepts some
[2:01] surrounding concepts to understand so
[2:04] that you have your foundations clear why
[2:06] we are doing this etc. So if we want to
[2:09] oversimplify what graceful shutdown
[2:12] means for our server, it we can
[2:14] basically say that we want to teach our
[2:16] server, we want to teach our back end
[2:18] good manners in the sense cannot stop
[2:20] abruptly when it is between a transition
[2:23] into a new deployment. It has to perform
[2:25] some kind of steps, some kind of good
[2:27] manner in the sense it cannot just slam
[2:30] the door when it is time to leave, when
[2:32] it is time to shut down. Instead, your
[2:35] back end, your application, it politely
[2:37] finishes whatever it is doing. It
[2:40] finishes its ongoing conversations, says
[2:42] goodbye to all the guests and cleans up
[2:45] after itself, then finally closes the
[2:48] door. That's what we mean by good
[2:50] manners. When you have guests over, when
[2:52] you're talking to them, when it's 9:00,
[2:55] when it's time to go to sleep, you don't
[2:57] just push your guests out of the door
[2:59] and slam the door on their face. There
[3:01] are some steps you have to perform. So
[3:03] it's similar in that way. And in this
[3:05] video, we'll talk about the art and the
[3:09] science of making your backend
[3:12] applications as good manner, as
[3:15] efficient as possible. And worrying
[3:18] about graceful shutdown will give your
[3:21] application a very good user experience
[3:24] and also avoid issues like data
[3:26] corruption like we just talked about. If
[3:29] you are in between a transaction some
[3:31] kind of payment transaction then we can
[3:34] avoid issues like double charging the
[3:35] customer and the transaction getting
[3:37] lost and processing refunds etc. Let's
[3:41] start with the first concept which is
[3:43] process life cycle management. Now we
[3:46] are talking about this because your back
[3:48] end is an application which will run as
[3:51] a process in some kind of server in some
[3:54] kind of computer. So every application
[3:57] runs in a server within a process. This
[4:00] is an important thing. It runs within a
[4:03] process. If you are familiar with
[4:04] operating system concepts, then uh it
[4:06] will make sense to you. Otherwise, not a
[4:08] big deal. You can just learn the term
[4:10] which is called process. Whatever you
[4:12] run, everything that runs in an
[4:14] operating system runs as a process. And
[4:17] like all the living things, every
[4:19] process has a life cycle. when it
[4:23] starts, how it starts, when it ends, and
[4:24] how it ends. So in a way they're born
[4:28] when the process starts and they live
[4:31] while the process is executing and they
[4:33] die when the process is terminated. This
[4:36] whole thing is called the life cycle of
[4:39] a process. Now for implementing or
[4:41] understanding graceful shutdown, we have
[4:43] to understand this process life cycle
[4:45] because that is very closely connected
[4:47] to how graceful shutdown is implemented.
[4:49] So this is our OS, the operating system
[4:53] where our process is running, our
[4:55] application is running. When your
[4:57] operating system decides that it's time
[5:00] for your application to stop running, it
[5:03] does not just pull the plug, right? It
[5:04] does not just kill the process. It
[5:07] follows a established protocol, an
[5:09] established protocol of communication.
[5:11] how to communicate with the process to
[5:13] say that it's time for you to stop and
[5:16] we are going to follow these these these
[5:17] steps and then we are going to stop it.
[5:20] So you can imagine it like a
[5:21] conversation between your operating
[5:23] system and your application which is
[5:25] running inside a process in your
[5:28] operating system. To simplify it, your
[5:30] operating system sends a message in the
[5:32] conversation like hey it's time for you
[5:34] to stop and your application returns a
[5:37] message that okay give me a few minutes
[5:40] or give me a few seconds realistically
[5:42] speaking then I'll stop myself or you
[5:45] can stop me and of course this
[5:47] conversation does not happen through
[5:48] text we are talking about programs here
[5:51] so they don't understand text and this
[5:54] whole communication between your
[5:56] application and your operating system.
[6:00] This whole communication this happens
[6:02] through a concept called signals. Now
[6:06] signals are an important concept in Unix
[6:09] operating system. When I say Unix
[6:11] operating system, we mean all the Linux
[6:15] operating system whatever you're
[6:16] familiar with the Arch Linux, Ubuntu
[6:19] etc. and also Macs. Mac has also
[6:23] originated from a Unix core a Unix
[6:26] kernel and mostly when we are talking
[6:28] about servers we mean Linux only because
[6:32] 99% of the time you'll see uh whenever
[6:35] we deploy our application in some kind
[6:37] of server some kind of cloud provider it
[6:39] usually selects a Linux operating system
[6:42] and deploys your application there
[6:44] you'll never see Windows except for some
[6:46] specialized use cases like Windows
[6:48] server etc mostly we use Linux based
[6:52] operating systems for deploying our
[6:53] servers. Now, Unix operating systems
[6:56] they have this concept called signals
[6:59] which is used for IPC. Again, if you are
[7:01] a computer science students, you'll know
[7:03] this term is called interprocess
[7:05] communication. Simply speaking, this is
[7:07] a technique using which two processes
[7:10] can communicate with each other with
[7:13] some established protocol which you
[7:15] don't have to worry about. Now, the way
[7:16] it works is you have your application
[7:19] here, right? It is running inside a
[7:22] process. This is a process. Your
[7:25] application is running inside a process
[7:26] and it registers some handlers. And what
[7:29] do we mean by handlers? Handlers are
[7:31] basically uh you can imagine some kind
[7:33] of code which waits and which is
[7:36] continuously running behind the scenes
[7:38] and it is waiting for a waiting for some
[7:42] kind of communication some kind of
[7:44] signal from your application for these
[7:47] signals right these operating system
[7:50] concepts of communicating between two
[7:52] processes these are called signals and
[7:55] your application registers creates some
[7:58] kind of handlers that detects
[8:00] Whenever these signals come and then it
[8:03] does something and we'll talk about what
[8:05] it does exactly and these handlers they
[8:08] basically say that they're basically
[8:10] telling to your operating system that
[8:12] when you want me to stop send me this
[8:16] specific message. Of course you cannot
[8:18] say that just stop. That does not work.
[8:20] It is text which is just human readable.
[8:23] So it has to be some kind of message.
[8:26] We'll talk about what kind of message it
[8:28] is. that your handlers your application
[8:30] using or through its handler saying that
[8:33] whenever you want me to stop you have to
[8:36] send me this specific message and I'll
[8:39] handle it appropriately. I'll handle
[8:41] I'll stop myself using predefined
[8:45] protocols using predefined steps. Let's
[8:48] talk about these signals. What do I
[8:49] mean? There are two major types of
[8:51] signals we'll talk about but one is sig
[8:55] term and the second one is sig kill this
[8:58] part this sig this basically means
[9:01] signal this also means signal and these
[9:03] are the commands you can say one is for
[9:06] termination one is for cl we'll soon
[9:08] talk about what is the difference
[9:09] between them now let's talk about the
[9:11] first one which is sig term now as I
[9:14] said sig the first part means obviously
[9:16] signal and the second part means
[9:18] terminate terminate Now sick term signal
[9:22] which means terminate. It is a polite
[9:24] way for your operating system to ask
[9:27] your application to shut down. It is not
[9:30] an extreme way. It is just a some kind
[9:32] of nudge. So imagine you are standing
[9:34] and someone just comes from behind and
[9:37] just pokes at your shoulder like hey you
[9:40] can imagine the sigtom signal something
[9:43] like that. It is a very gentle nudge and
[9:46] it means that whenever your operating
[9:48] system sends a s term signal to your
[9:51] application it means that hey excuse me
[9:53] could you please finish up and leave
[9:55] right it is a very gentle request and
[9:58] because of that your application your
[10:00] back end has an opportunity to complete
[10:04] whatever it is already doing right it it
[10:06] it does not have to leave that moment
[10:08] only it has some kind of window we'll
[10:11] talk about what kind of window it has
[10:13] some kind window a few seconds to
[10:14] complete whatever it is doing. Now what
[10:17] it might be doing? So since we are
[10:19] talking about back end an HTTP back end
[10:22] it might be processing some requests
[10:25] that is the primary thing your back end
[10:27] does your client your front end whatever
[10:30] your client have some kind of app some
[10:32] kind of web app some kind of chrome
[10:34] extension whatever your client is it
[10:36] sends HTTP requests to your back end and
[10:39] your back end processes those and
[10:40] returns some kind of response at a
[10:43] random point of time your back end is
[10:45] probably processing let's say 10 or 12
[10:47] requests And if your application is big
[10:50] enough, let's say it is processing
[10:52] around 500 or 600 requests concurrently
[10:55] at one point of time. So when it gets a
[10:58] sdum signal, it's time for it to finish
[11:02] processing those requests. Let's write
[11:04] it down whatever it does. First, finish
[11:08] existing requests. That's the first
[11:10] thing. Second, clean up resources. We'll
[11:14] talk about what does cleanup actually
[11:16] mean for your back end. And the third is
[11:19] exit. Now we'll talk about we'll go deep
[11:21] into one and two just a bit after we
[11:24] talk about both summ. But for now let's
[11:28] just keep it very high level. Now we
[11:31] already understood that sik term is a
[11:33] very gentle request from your operating
[11:35] system to your application to your back
[11:37] end to finish up whatever it is doing
[11:39] and clean up resources and leave
[11:40] gracefully. So who exactly uses this
[11:44] kind of signal? Now this signal is
[11:46] mostly used by deployment systems or
[11:49] process managers or orchestration
[11:51] platforms like Kubernetes etc. Basically
[11:54] any kind of system that you have
[11:55] established for managing your process.
[11:59] It can be a Kubernetes or something like
[12:01] systemd or or PM2 if you are familiar
[12:04] with PM2 process manager. So these
[12:07] things these systems these tools they
[12:11] use this signal which is sig term to
[12:13] properly let your application finish
[12:15] whatever it is doing and clean up and
[12:17] leave gracefully. Second I forgot about
[12:20] another important signal which is sig
[12:24] int. We have the kind of signal which is
[12:27] second as I said the first part this is
[12:30] called signal and this is for this case
[12:34] is an interrupt an interrupt. Now when
[12:37] does this happen? If you are a developer
[12:39] you probably already using this which is
[12:42] the most famous use case of this signal
[12:45] is control + c. If you have worked with
[12:48] any kind of command line applications,
[12:50] any kind of terminal based applications
[12:52] then you have most probably used this uh
[12:54] some kind of process is running some
[12:56] kind of task is running and if you want
[12:58] to abruptly close it at that moment you
[13:00] can press Ctrl C in your keyboard and
[13:03] that process is instantly stopped. Say
[13:05] for example here I am running a back end
[13:08] a backend process in my local of course
[13:11] it is a go based back end and this is
[13:14] currently running it is ready to accept
[13:16] request and it is serving any kind of
[13:18] client that is sending request to it now
[13:20] if I want to close it what do I do I
[13:23] just press control and c in my keyboard
[13:26] and here you can see that we have of
[13:28] course implemented graceful shutdown for
[13:30] this application that's why we are
[13:31] logging whatever is happening in our app
[13:34] but For now, let's focus on this part
[13:37] where it says that a signal has been
[13:40] received and the signal type is an
[13:42] interrupt signal. As we saw, this
[13:45] requires a user a developer to press
[13:49] some key in this case control C using a
[13:53] keyboard. This is mostly used during
[13:55] development environments. We as
[13:57] developers mostly use it process to
[13:59] process communication. when process to
[14:01] process communication is happening they
[14:04] normally don't use it since a sig
[14:06] interrupt based signal uh requires some
[14:09] kind of key press control C. So it is
[14:11] also called a user initiated shutdown
[14:15] and in pretty much all the cases you
[14:17] want to handle the signal sig int the
[14:21] same way you are handling sig turn. If
[14:24] you think about it, it makes sense. It
[14:25] does not matter whether your process,
[14:27] whether your back end is running in a
[14:29] development environment in your local
[14:31] and you want to stop it using Ctrl C
[14:34] versus if it is running in your cloud
[14:37] provider in let's say it is running
[14:40] inside an AWS EC2 instance and you are
[14:43] using a process manager called PM2 is a
[14:46] process manager and you have deployed
[14:48] your back end in a EC2 instance. So when
[14:52] there is time to stop your application,
[14:55] you'll be using PM2 in some kind of
[14:58] programmatic way or manually. And PM2
[15:01] will send a signal to your back end
[15:02] which will be SIG term signal. As I
[15:04] said, sig int signal will be used by
[15:07] developers because it requires a key
[15:08] press. Sig term signal will be used by
[15:12] programs. In both these cases, we will
[15:14] want to handle our shutdown process the
[15:17] same way. It does not really matter if a
[15:20] human is initiating it or a program is
[15:22] initiating it. The what matters is the
[15:24] intention we want to shut down. So we
[15:27] want to shut down in a clean way, a
[15:29] graceful way. Now let's talk about the
[15:31] final thing which is let's write it in
[15:34] red since it is a kill signal which is
[15:37] sig kill. As I said the first part means
[15:40] signal and the second part is the actual
[15:42] command which is a kill command and it
[15:45] is exactly as it sounds like we want to
[15:48] instantly kill the application. The
[15:50] interesting thing about this signal is
[15:52] this cannot be caught or it cannot also
[15:55] be ignored which means that in our
[15:57] application we cannot register some kind
[16:00] of handler and those handlers will be
[16:03] able to do some kind of tasks. they will
[16:05] be able to do some kind of cleanup etc
[16:08] etc when they receive s kill signal that
[16:11] will not happen because this particular
[16:13] kind of signal it cannot be detected by
[16:16] our application our application is not
[16:19] given that kind of permission right that
[16:21] kind of capability or also it cannot be
[16:25] ignored which means that you cannot say
[16:27] since I was not able to detect it which
[16:29] basically means that I'll just ignore it
[16:31] we don't have to really stop that also
[16:33] does not happen. So if your application
[16:36] is sent a kill signal, it will not be
[16:40] able to detect it and it has to stop at
[16:43] that particular moment. Nothing else
[16:46] happens. It just stops. That's why it is
[16:48] called a kill signal. You can imagine it
[16:50] as a nuclear option. This is the
[16:52] equivalent of instead of doing this,
[16:55] clicking on your system icon and
[16:59] clicking on shutdown, you what you do,
[17:01] you just go to your power plug and you
[17:03] just pull the plug. That's it. Your
[17:06] computer just dies. That is exactly how
[17:08] signal works. And this is why graceful
[17:12] shutdown is an important concept. If you
[17:14] don't respond, if you don't respect the
[17:18] polite signals and what do I mean by
[17:20] polite signals? Sit term and sing int.
[17:23] These are the polite signals which let
[17:25] you to finish whatever you are doing
[17:28] which let you to clean up and which let
[17:30] you to gracefully exit. If you don't
[17:31] respect those signals then eventually of
[17:34] course you will receive a kill signal.
[17:36] So you will have to stop and you don't
[17:38] even get the opportunity to clean up
[17:40] after yourself. Now that we have a very
[17:44] high level idea about uh three different
[17:46] kinds of signals the polite signals, the
[17:48] impolite signals and what exactly
[17:50] happens. Let's talk about two important
[17:53] things here that we briefly talked
[17:55] about. The first one is what does it
[17:59] mean by finishing existing requests and
[18:01] what does it mean by cleaning up
[18:03] resources. Right? These are the two
[18:05] important steps which happens during a
[18:07] graceful shutdown process. The first
[18:09] important part of a graceful shutdown
[18:11] which is stopping on the-fly request.
[18:13] What do we mean by on the-fly requests?
[18:16] Your HTTP server your back end it is
[18:19] able to cater to or it is able to
[18:22] process multiple requests at the same
[18:24] time or concurrently basically. So when
[18:28] it is time to stop your back end, when
[18:31] it is time to stop your server, at that
[18:33] point it is possible that your back end
[18:36] is already processing a couple of
[18:38] requests. Now it can be 10, 12 or it can
[18:41] be hundreds or it can be thousands
[18:43] depending on the scale of your server.
[18:45] And that's what you mean by on the-ly
[18:47] requests. The requests which are already
[18:50] getting processed by your server at a
[18:52] particular time. Now to understand this,
[18:54] you can imagine a restaurant. Let's say
[18:56] you have gone to a restaurant with your
[18:59] friends and for some reason the
[19:01] restaurant has to close whether it is
[19:03] time for it to close it is the closing
[19:05] time let's say something like 10:30 11
[19:08] in the night or some other reason but
[19:10] the point is the restaurant has to close
[19:12] what exactly happens the the restaurant
[19:14] owners they cannot just come up and turn
[19:17] all the lights off and they cannot just
[19:19] throw you out of the restaurant right
[19:20] not a good idea instead what happens the
[19:23] restaurant owners they will Ask someone
[19:26] at the reception or at the gate to stop
[19:30] allowing new customers, right? Stop
[19:32] allowing new people to get into the
[19:35] restaurant first. That's the first step
[19:37] that happens. You don't want new
[19:38] customers that you have to deal with
[19:40] that you have to say no to. First thing
[19:42] that you have to take care of. Second
[19:44] thing is they will announce to all the
[19:47] existing customers, all the existing uh
[19:50] people in the restaurant who are already
[19:52] having their meal. They'll announce to
[19:54] them that it is time for us to close up.
[19:56] You have let's say 15 minutes, 20
[19:58] minutes so that you can finish your
[20:01] meal. Take your time. 15 20 minutes
[20:04] should be more than enough to finish
[20:06] whatever you're having and then please
[20:08] leave the restaurant, pay your bills, of
[20:10] course, pay your bills and pay your tips
[20:14] and leave the restaurant. That's exactly
[20:16] how it plays out in this situation. Now
[20:19] imagine the same situation for our back
[20:22] end for our application and we call that
[20:25] process as connection draining which
[20:27] means that when your application
[20:30] receives a shutdown signal. Now it can
[20:33] be sig term sent from some kind of
[20:35] process or it can be a sig int sent from
[20:39] a control c based process from some kind
[20:43] of developer. Right? The first thing
[20:45] that it has to do is stop accepting new
[20:49] connections. As I said, the first thing
[20:51] that you have to do is stop letting new
[20:54] customers get into the restaurant. Same
[20:55] way, the first thing your application
[20:58] has to do is stop accepting new
[21:00] connections, which makes the whole
[21:02] situations more messy, more difficult to
[21:03] deal with. That's the first thing. stop
[21:06] accepting new connections, new requests
[21:09] from any kind of client so that we can
[21:11] deal with the existing connections, the
[21:13] existing requests that are already being
[21:15] processed by our server and we let them
[21:18] finish as soon as possible. Now the
[21:20] implementation of connection draining
[21:23] this will obviously be different
[21:25] depending on the architecture of the
[21:28] application that we're dealing with. So
[21:30] for example for HTTP servers for our
[21:33] back end the core back end the HTTP back
[21:35] end this will mean that it has to stop
[21:38] accepting new HTTP requests from any
[21:41] kind of client and allow inflight
[21:44] requests on the fly requests the
[21:46] existing requests to finish to complete.
[21:49] The same way if we are talking about a
[21:51] database application now as we have
[21:53] already discussed in the previous videos
[21:55] database is also a backend it can be
[21:58] imagined as a back end. It is a back end
[22:00] just not in the sense that we talk about
[22:03] when we are talking about an HTTP back
[22:04] end but it is still a back end. It is it
[22:07] is still an application. Now for a
[22:10] database based application what it has
[22:12] to do it has to finish all the existing
[22:15] queries or all the existing transactions
[22:18] and it has to stop taking new
[22:20] transaction or taking uh new queries
[22:22] into execution before it closes the
[22:25] connection. Same way for a websocket
[22:28] based connections it has to first notify
[22:32] the clients that it is closing then
[22:35] close the socket. It cannot just close
[22:36] the socket abruptly. So depending on the
[22:39] application architecture HTTP back end
[22:41] database websocket the the technical
[22:44] steps of implementing graceful shutdown
[22:47] will be different but the highle idea is
[22:49] the same. Stop accepting new
[22:51] connections. Stop accepting new
[22:53] requests. finish the existing ones and
[22:56] then close the connection. Three-step
[22:57] process. Now, the problem here is the
[23:00] challenge with connection draining is
[23:02] the timing of it because you want to
[23:05] give the existing connections enough
[23:08] time to complete their work but you
[23:10] cannot really wait as long as they need.
[23:13] There should be some kind of limit. So
[23:15] most production systems, most backend
[23:18] systems, they will implement some kind
[23:20] of timeout mechanism will have some kind
[23:23] of timeout. For example, 30 seconds or
[23:26] let's say 60 seconds. It depends on you.
[23:28] Mostly the common thing is 30 seconds.
[23:31] And this will be the maximum duration
[23:33] your system will wait for you. After
[23:35] that, we'll just stop, right? We'll give
[23:38] you 30 seconds to finish whatever
[23:40] requests that you are processing. And
[23:41] most of the time, it is fine if you're
[23:43] not accepting new requests. If you're
[23:45] not accepting new connections, then 30
[23:47] seconds should be more than enough to
[23:49] finish up all the existing requests. But
[23:52] if for some reason for some kind of
[23:54] blocking operation, you cannot finish
[23:56] within this window, then we'll be
[23:58] forcefully stopped. We do have a backup
[24:01] plan. We cannot just wait for our system
[24:03] for our back end to process all the
[24:05] requests and by taking as long as it
[24:07] needs, right? We cannot let that happen.
[24:09] There has to be some kind of limit and
[24:11] the timeout is that hard limit. you have
[24:14] exactly this amount of time to finish
[24:16] whatever you are doing. Now choosing
[24:18] this timeout also creates a very
[24:21] interesting design consideration because
[24:24] the question is how long exactly should
[24:27] you wait. If it is too short then you
[24:30] risk interrupting actual legitimate
[24:33] operations. But if it is too long your
[24:36] whole shutdown process it becomes very
[24:39] sluggish and it it eventually impacts
[24:43] your deployment speed your system
[24:45] responsiveness. So the time the amount
[24:48] of timeout it depends on your
[24:51] application's typical request duration
[24:54] and your operational requirements. So
[24:56] this is not a hard and fast rule 30
[24:59] seconds 60 seconds you have to
[25:01] understand your systems the kind of
[25:03] requests that you are processing if it
[25:05] is normal if you are talking about
[25:07] traditional normal back end then 30
[25:09] seconds should be more than enough but
[25:10] we are talking about websockets or if we
[25:14] are talking about other more complicated
[25:15] architectures then you have to
[25:17] understand your system and decide a
[25:20] timeout which suits you and your system
[25:23] accordingly. This whole connection
[25:25] training also requires some kind of
[25:27] coordination between your load balancers
[25:29] and your service discovery systems which
[25:31] means that it also has to work with your
[25:34] health check systems and registering and
[25:36] dregistering with your service
[25:38] discovery. Now these are a little
[25:40] advanced stuff. Service discovery
[25:41] basically means that if you have
[25:43] deployed a set of applications let's say
[25:46] your backend your database your elastic
[25:48] search instance after deployment how
[25:51] they connect with each other how they
[25:52] communicate with each other this part of
[25:55] the workflow is the responsibility of
[25:58] your service discovery tool service
[26:00] discovery mechanism anyway moving on the
[26:03] second thing that we talked about is
[26:05] cleanup or resource cleanup if you are
[26:09] working on your desk You have a working
[26:11] area and it is time for you to leave the
[26:13] house or it is time for you to go to
[26:15] sleep. Before you leave your desk, you
[26:17] do some kind of clean up, right? If you
[26:19] have been having your coffee, you take
[26:21] out the cup and put it in the sink or if
[26:24] you manage some of our cables, etc.,
[26:26] etc., like we all have some kind of tiny
[26:29] cleanup stuff before we leave our desks.
[26:31] Same in the context of our backend
[26:34] application. When we say resources, it
[26:36] means that things like file handles or
[26:39] network connections or database
[26:41] connections or temporary files or caches
[26:44] or any other system resources that the
[26:48] application had acquired during its
[26:50] execution, it has to let go of those.
[26:53] For example, uh when your application
[26:55] was running, when your back end was
[26:56] running, you tried to access a
[26:59] particular location in your file system.
[27:01] And the way file system access works
[27:04] with back end with programs is you have
[27:06] to send a signal to your operating
[27:08] system. It provides you a handle to that
[27:11] file. There is a protocol the way a
[27:14] process a backend application can access
[27:16] the underlying file system. But speaking
[27:19] at a very high level, you get a kind of
[27:21] handle to your file system which you
[27:24] have to let go which you have to clean
[27:26] up at some point otherwise that handle
[27:28] will keep running and you will acquire
[27:31] more and more and more memory which
[27:33] basically means that you'll keep eating
[27:35] your RAM random access memory and at
[27:37] some point you will run out of it.
[27:40] Right? So cleaning up after your file
[27:42] handles is important. But the most
[27:45] common kind of resource cleanup that
[27:48] we'll see is cleaning up after a network
[27:50] connections. The our operating system or
[27:53] OS which is the mediator. Let's say you
[27:57] have your application here or your back
[28:00] end here and this is the internet. You
[28:04] receive all kind of requests but all the
[28:06] requests they go through your operating
[28:08] system before it reaches your
[28:10] application. Your operating system which
[28:12] is the actual driver which receives all
[28:15] the requests from your network card and
[28:17] provides you right. So obviously it it
[28:20] will have all the knowledge about all
[28:21] the network connections that you have
[28:23] and typically operating systems they
[28:25] limit the number of file handles as I
[28:29] already said and also network
[28:31] connections a particular process can
[28:33] have open simultaneously. The same way
[28:35] if you don't clean up your file handles
[28:38] you will run out of memory. The same way
[28:40] network connections also if you don't
[28:42] give up a network connection after
[28:45] dealing with it then eventually you will
[28:47] run out of memory or you will face some
[28:49] kind of performance issues. If we are
[28:51] talking about database connections
[28:53] before your application shuts down or
[28:55] before your backend process is shut down
[28:58] the database transactions that your
[29:01] backend was dealing with they either
[29:03] have to be committed or rolled back
[29:05] explicitly by your application. If you
[29:07] don't then those transactions might get
[29:11] into an inconsistent state which might
[29:13] lead to things like deadlocks or data
[29:16] corruption and all different kinds of
[29:18] issues. Right? These these are things
[29:20] that we mean when we say resource
[29:22] cleanup file handles, database
[29:24] connections, network connections etc.
[29:26] And one thing to keep in mind is when we
[29:28] are cleaning up after our resources in
[29:31] our whole graceful shutdown workflow, we
[29:35] want to clean up resources in the
[29:37] reverse order of the way we acquired
[29:40] them. So let's say here you established
[29:43] a radius connection, then you
[29:45] established your DB connection and
[29:47] whatever. So when you are giving up your
[29:50] resources, you should go the reverse
[29:52] order. And why do we need to do this? So
[29:54] that we can prevent situations where we
[29:56] are not cleaning up a resource. We are
[29:59] not cleaning up an operation which
[30:01] depends on the previous operation.
[30:03] Right? That's the reason we clean up the
[30:05] resources in the reverse order of the
[30:08] way we acquired. Right? That is another
[30:10] thing that you have to keep in mind when
[30:12] you are implementing your graceful
[30:14] shutdown. I know that we typically avoid
[30:16] looking at code in this particular
[30:18] series. But just to give you some kind
[30:20] of context, you don't have to understand
[30:21] this code. I just want to show a pretty
[30:24] practical and realistic example so that
[30:27] we don't have just a very hollow
[30:29] understanding of the graceful shutdown
[30:30] procedure. Now we'll quickly just go
[30:33] through the whole thing that we just
[30:35] discussed. But this time we'll just look
[30:36] at the code. Now as I said the first
[30:39] thing that you do is we want to register
[30:40] some kind of handler which will wait for
[30:43] some kind of signals. So this is what we
[30:45] are doing. Again this is a golang code.
[30:47] You don't have to understand it. You
[30:49] just follow the narrative and that's
[30:51] more than enough. Now here at this step
[30:53] we are registering a handler during
[30:55] using some kind of context which is a
[30:56] golang concept but we are waiting for
[30:58] interrupts from our operating system.
[31:01] And if we receive an interrupt we call
[31:04] this function which is a shutdown
[31:06] function which is a graceful shutdown
[31:08] function. And what do we mean by
[31:09] gracefully shutdown? Let's go inside
[31:11] this. What do we see first? What we are
[31:13] doing? We are shutting down our HTTP
[31:15] server. Since this is a back end
[31:17] application, the core part of this is
[31:18] the HTTP engine. The first thing that
[31:21] we're doing is we are calling a method
[31:23] which is provided by our frameworks.
[31:25] Typically, whatever framework, whatever
[31:26] library that you are using for your HTTP
[31:29] server, they provide you with some kind
[31:31] of function so that when you call it,
[31:33] they internally the library internally
[31:36] stops receiving additional connections
[31:37] and cleans up and finishes whatever the
[31:40] existing connection it has. Then this
[31:43] function finishes. Then what we doing?
[31:45] we are closing our database. Same way
[31:47] the database also it stops receiving
[31:48] additional queries, additional
[31:50] transactions and it finishes the
[31:51] existing ones and it gives up whatever
[31:54] handle it has, whatever database
[31:56] connections it has. As you already know
[31:59] the way our backend and our database
[32:01] connect is through TCP through TCP
[32:04] connections. You can imagine this is our
[32:07] app, this is our back end and this is
[32:10] our database right kind of database. The
[32:13] way these can connect is through TCP.
[32:16] This is the TCP protocol. So for our
[32:19] back end to connect to our database, it
[32:22] has to have a TCP connection which is an
[32:26] active connection running. That's the
[32:28] only way our back end can connect to our
[32:30] database. It can communicate with our
[32:31] database. Of course when we are talking
[32:33] about pooling database pooling we have a
[32:36] number of these connections active with
[32:38] our database and we use a particular
[32:42] connection from this pool of connections
[32:44] to communicate with our database. When
[32:46] we want to close the database
[32:48] connections the database first has to
[32:50] stop accepting new queries using these
[32:53] connections using these paths. It will
[32:55] finish whatever existing queries
[32:56] existing transaction that is already
[32:58] processing. Then we'll start closing all
[33:02] these paths one by one. That is exactly
[33:05] what we mean by cleaning up our database
[33:07] resources and in the end we are also
[33:10] cleaning up our background job
[33:11] processing server which is using radius.
[33:14] So internally this function also closes
[33:17] our radius connection and after all this
[33:20] we have successfully gracefully shut
[33:22] down. So if you want to take a look at
[33:23] this, let's say, let me just clear this
[33:26] and let's start our server first task
[33:30] run and let me press Ctrl C which will
[33:33] send an interrupt signal to our back
[33:35] end. Then it can initiate the graceful
[33:39] shutdown procedure. So I pressed Ctrl C.
[33:43] It took some time since there are no
[33:45] in-flight requests. This is a pretty
[33:47] locally run back end. It was able to
[33:51] shut down instantly but it still we saw
[33:53] that it still took around 1 second of
[33:55] time before it could properly shut down.
[33:58] So if you look at the logs we can see
[34:00] that for starting our server we the logs
[34:02] were connected to the database starting
[34:04] our background job server and finally we
[34:06] started our server. This was our start
[34:10] log up to this point. All of this were
[34:12] our start logs. Then at this point as
[34:15] you can see the control C here when we
[34:18] pressed our control C the first thing
[34:19] that we did is we closed our database
[34:22] connection closed our database
[34:23] connection we stop our background job
[34:25] processing server all these logs are
[34:27] coming from async Q which is the
[34:29] background job processing library that
[34:31] we we are using so when it received the
[34:34] shutdown signal when we called the
[34:36] method which shuts down all the radius
[34:39] connections whatever that it internally
[34:41] does it also logged some messages like
[34:44] starting gracefully shutdown waiting for
[34:46] all workers to finish all workers have
[34:48] finished and exiting and finally we log
[34:50] a message that the server has exited
[34:53] properly and that's how we stop our
[34:55] server so this whole workflow is called
[34:57] the process life cycle starting and the
[35:01] running phase and the stopping phase and
[35:03] this part is called the graceful
[35:05] shutdown procedure this is very
[35:07] important especially when we are
[35:09] deploying our applications when we don't
[35:11] want to risk corrupting our inflight
[35:13] requests and corrupting our workflows,
[35:15] any kind of workflows and providing a
[35:18] very good a very delightful user
[35:20] experience to our customers to our
[35:22] users. So that's pretty much all you
[35:24] need to understand about graceful
[35:26] shutdown. You don't really have to
[35:28] understand the code because most
[35:29] probably you'll be using some kind of
[35:31] library some kind of framework can be
[35:33] nodej can be go it can be rust and
[35:35] python and most of the frameworks they
[35:37] have these code available which you can
[35:39] just copy and paste for implementing the
[35:42] graceful shutdown workflow. But it is
[35:44] important that you understand what
[35:46] exactly happens when you do gracefully
[35:49] shutdown and why it is important. That's
[35:52] why we talked so much about it in this