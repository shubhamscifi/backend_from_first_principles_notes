# Transcript — "4. Benefits of learning backend engineering from first principles"

Source: YouTube auto-generated (ASR) captions, fetched via yt-dlp json3 track, English.
Video: https://www.youtube.com/watch?v=6fqZs5Z3k9A (Sriniously, 610s / 10:10, uploaded 2024-09-25)

**ASR quirks to keep in mind while reading** (noted once here rather than corrected inline in quotes below and in NOTES.md, per quote-discipline — the notes paraphrase around these rather than "fixing" them inside quotation marks):

- "goang" → Golang / Go
- "Axiom" (at ~0:55, in the list of Rust libraries) → almost certainly **Axum**, the Rust web framework
- "uh pedantic" (~0:54) → **Pydantic**, the Python validation library
- "ctOS or cosos" (~1:52, ~2:10) → **CTOs or CXOs**
- "Asing code" (~5:31) → most likely **async code** (garbled by ASR)
- "fa in new language" (~4:48) → likely "**fairly** new language"
- "dogs" (~2:47, ~7:27 area) → **docs** (documentation)
- "toolet" (~9:16) → likely **toolkit**
- "sols" (~7:23) → **solves**
- "in state" (~7:29) → likely "**instead**"
- "text tag" (~7:53) → likely "**tech stack**"
- "even streaming" (~7:49, re: Kafka) → likely "**event** streaming"
- "docks" (~0:49, "through docks of different libraries") → **docs**
- "buck" (~2:02, "where the buck could be") → almost certainly **bug** (the sentence is about finding software bugs)
- "bag" (~8:05, "apply your bag knowledge") → **backend**
- "noes" (~5:38, "clearly as concepts and in noes") → ambiguous; likely **Node[.js]**, possibly "nodes"
- On-screen whiteboard text is stylized cursive (Excalidraw draw-tool font); e.g. "Syntan fatigue" = "Syntax fatigue", "Mor EMPLOYBLE" = "More employable". Exact on-screen spellings are preserved in the image captions in NOTES.md; the spoken/intended words are used in prose.

---

```
[0:00] imagine you are a newly joined software
[0:05] engineer perhaps a front-end developer
[0:07] by trade and you've been asked to fix a
[0:10] bug in the backend code base and what
[0:12] are some challenges you can face
[0:14] probably the back end is written in a
[0:15] language you're unfamiliar with or maybe
[0:17] it's a language you know but the bigger
[0:19] question is where do you even start
[0:21] where do you look for the issue without
[0:23] getting lost in the complexity of the
[0:25] code or let's imagine you've been tasked
[0:27] to create an API from scratch in this
[0:29] situation how how do you form the mental
[0:31] map of the code base stick to the
[0:33] standards and ensure you're not breaking
[0:35] anything one scenario could be you are a
[0:37] backend engineer in typescript or goang
[0:41] and you're suddenly asked to jump into a
[0:42] different language let's say rust or
[0:44] python now how do you get up to speed
[0:47] quickly without wasting hours looking
[0:49] through docks of different libraries
[0:51] let's say fast API or uh pedantic or for
[0:55] rust it's it could be Axiom or any other
[0:57] Library it could be an orm like SQL
[1:00] Alchemy or diesel so the question is how
[1:03] do you apply your existing knowledge in
[1:05] a new environment without Reinventing
[1:07] the wheel now this is where learning
[1:09] back and from first principles becomes
[1:11] invaluable the ability to break down
[1:14] complex systems into their most basic
[1:16] and Universal components gives you a
[1:18] massive Edge like one
[1:22] seeing the big
[1:24] picture right when you enter an existing
[1:27] codebase instead of being overwhelmed by
[1:29] its structure or the complexity of its
[1:31] engineering you can mentally separate
[1:33] out the different parts of the system
[1:35] and work on them in an isolated way
[1:38] you'll be able to identify the core
[1:39] Logic the routing layers the database
[1:41] connections and the over engineered
[1:43] pieces and by filtering out these noises
[1:46] you can start making changes or fixing
[1:49] bugs with confidence and this is
[1:51] something you might have noticed in
[1:52] senior Engineers or ctOS or cosos they
[1:55] can just look at any code or any
[1:58] particular code base and they'll quickly
[2:00] get a fair idea of what's going on or
[2:02] where the buck could be because a human
[2:05] brain is very good at picking up
[2:07] patterns senior Engineers or ctOS they
[2:10] subconsciously pick up these patterns so
[2:12] they don't have to actually use this
[2:14] deliberately but my question is why wait
[2:17] for years of experience you can
[2:18] deliberately practice from day one and
[2:21] get good at this in let's say 6 months
[2:24] or 1 year now the second thing is faster
[2:28] onboarding
[2:32] when you understand the first principles
[2:34] behind backend engineering like how HTTP
[2:36] Works how databases interact with apis
[2:39] or how requests flow through the
[2:41] middleware you can dive into any
[2:42] language or framework and find your way
[2:45] around it you no longer need to spend
[2:47] hours going over Library specific dogs
[2:49] once you have learned the Core Concepts
[2:51] behind authentication or routing or
[2:53] middleware and database interaction the
[2:55] syntax is secondary you'll be able to
[2:58] cut through the noise focusing on the
[2:59] logic instead of the syntax this allows
[3:02] you to develop a deep sense of
[3:04] familiarity with a codeb much faster
[3:06] than if you're focused solely on syntax
[3:08] or language specific features now the
[3:11] third thing is 10x
[3:14] faster in new
[3:18] projects when you start a new project
[3:20] from scratch having backend knowledge
[3:22] grounded in first principles helps you
[3:24] move with Incredible speed and precision
[3:27] you'll be able to create MVPs with
[3:28] production quality code far faster
[3:30] because you'll be working from a deep
[3:33] understanding of the systems needs not
[3:34] just following boiler plate tutorials
[3:36] you'll know how to structure your routes
[3:38] set up database connections and
[3:40] Implement critical functionalities like
[3:41] caching or error handling or logging
[3:44] without constantly referencing
[3:46] documentations and the fourth
[3:48] is
[3:50] syntax
[3:52] fatig learning a new language can be
[3:55] overwhelming enough but if you're unsure
[3:58] of what concepts to learn next after
[4:00] grasping the syntax or if you don't know
[4:02] how to apply that syntax to solve actual
[4:05] problems uh backend engineering problems
[4:07] can lead to frustration or even burnout
[4:10] first principles reduce this syntax
[4:12] fatigue because once you understand the
[4:14] fundamental building blocks switching
[4:16] between languages is no longer a
[4:18] daunting task you know the problems you
[4:19] are solving and now it's just about
[4:21] applying the right syntax and libraries
[4:23] so for example you work as a nodejs
[4:26] developer and you want to transition
[4:29] into a rust backend engineer right so
[4:32] how do you do it you'll obviously look
[4:35] for a complete end to endend project of
[4:38] how to create a back end in Rust uh at
[4:41] least four and 5 hours and it has to
[4:44] also maintain all the production quality
[4:46] standards now the problem with that is
[4:48] rust is a fa in new language and the
[4:52] amount of resources that we have for
[4:53] node the amount of Project based
[4:56] resources that we don't have for rust so
[4:59] how do you get good at it right and you
[5:03] constantly worry about it I'm not
[5:04] finding any projects I'm not finding any
[5:06] good resources you're good at basic
[5:08] syntax right how to handle different
[5:10] types of data structures in Rust and
[5:12] write basic programs but how do you
[5:14] cross that threshold and actually build
[5:17] an end to-end production quality project
[5:19] so this is where the principles come in
[5:21] so imagine you understand the different
[5:23] layers of the back end for example you
[5:25] start from routing and you go to
[5:26] middleware and uh there is database
[5:29] interactions there is logging there is
[5:31] error handling and there is Asing code
[5:33] everything right you understand all the
[5:35] different components clearly as Concepts
[5:38] and in noes so what is the next step you
[5:41] understand basic Syntax for rust right
[5:43] so you start a rust project with
[5:46] whatever project layout that is
[5:47] recommended by the community and you
[5:50] target each component separately you
[5:52] know how a production quality code looks
[5:54] like for routing you know how it looks
[5:56] like for validation and you know how it
[5:58] looks like for data interactions and
[6:01] repository pattern and handlers and
[6:03] authentication authorization you know
[6:05] all the good patterns now you just have
[6:07] to convert your rust based syntax into
[6:09] that pattern let's say you want to
[6:12] tackle validation so you go look up how
[6:14] to do validations in Rust you most
[6:17] probably will find a library or some
[6:19] kind of standard Library pattern of
[6:21] implementing validations now you know
[6:23] the syntax and you already know what are
[6:26] the best practices and patterns and you
[6:28] now you mix them up now you have a
[6:30] module of validation in Rust which is
[6:33] production quality and now you keep
[6:35] repeating this pattern for every single
[6:37] module let's say for authentication and
[6:39] for all your rest API logic and in no
[6:43] time in 2 3 days you'll have a fully
[6:45] fledged production quality codebase in
[6:47] Rust now the next thing is choosing the
[6:49] right tool for the right job and this is
[6:51] something I see Engineers face a lot of
[6:55] problems with every day right because we
[6:57] are stuck with our labels we think we
[7:00] are a nodejs backend developer or we are
[7:02] a ruby backend developer when we Face
[7:04] requirement that we have to build this
[7:06] module which has to have very high
[7:08] concurrency demands right or a very low
[7:11] latency demands so we are stuck with
[7:14] whatever language that we usually work
[7:16] with and the confidence to reach out for
[7:19] the best tool we cannot get hold of that
[7:22] by understanding the core problems back
[7:23] in engineering sols data persistence or
[7:26] request handling security scaling you'll
[7:28] also gain the ability to choose the the
[7:29] right tool for the right job you won't
[7:31] be limited by your framework or your
[7:33] language or your library you'll know
[7:35] exactly which tool to use which language
[7:37] to use and which framework to use you'll
[7:40] understand when it makes sense to use
[7:41] something like redis for caching or
[7:44] postgress for relational data or mongodb
[7:46] for unstructured data or let's say Kafka
[7:49] for realtime even streaming independent
[7:51] of the text tag you're currently working
[7:53] with and the last thing
[7:54] is
[7:57] more employable
[8:02] and this is what most of us want right
[8:04] in today's rapidly changing Tech
[8:05] landscape being able to apply your bag
[8:08] knowledge across languages and
[8:09] Frameworks makes you incredibly
[8:12] versatile and thus more employable
[8:14] employers want Engineers who can think
[8:16] critically independently who can join
[8:18] any team and begin contributing value
[8:21] quickly by mastering backend principles
[8:23] you become that adaptable engineer who
[8:25] is not confined by a specific language
[8:28] or stack but in state has the ability to
[8:30] solve problems in any environment now
[8:32] the good news is that you don't need to
[8:34] wait for years of experience to develop
[8:36] these skills you can start deliberately
[8:39] practicing today by focusing on the Core
[8:42] Concepts that remain the same across
[8:44] every backend system like routing
[8:45] database or authentication you can build
[8:48] your own internal compass for navigating
[8:50] new territories the goal is not just to
[8:53] solve problems when they arise but to do
[8:55] so with confidence and efficiency and
[8:58] with time you will develop a Natural
[8:59] Instinct for approaching any backend
[9:01] code base or project no matter how
[9:03] unfamiliar it may seem at first now
[9:05] learning backend from first principles
[9:07] elevates you from a framework specific
[9:09] developer to a true software engineer
[9:12] one who is not limited by a particular
[9:14] stack or toolet but understands the core
[9:17] problems backend engineering solves this
[9:20] Freedom allows you to explore new
[9:21] languages Frameworks and architectures
[9:24] with ease and positions you as a
[9:26] valuable asset in any engineering team
[9:29] so whether you are a front-end developer
[9:30] looking to expand your skill set or a
[9:32] backend engineer wanting to transition
[9:34] into a new language learning backend
[9:37] from first principles will supercharge
[9:39] your growth and Empower you to build
[9:41] your own robust scalable and
[9:43] maintainable system in any environment
[9:46] so what are these principles anyway and
[9:48] when I say principles I don't mean a
[9:50] list of Rules by first principles I mean
[9:53] some foundational blocks or foundational
[9:55] components around which the rest of the
[9:57] code base revolves at all times no
[9:59] matter how small or how big it is a
[10:02] generic map of the backend engineering
[10:04] territory which helps you find the way
[10:06] and we will start exploring the map from
[10:09] the very next video
```
