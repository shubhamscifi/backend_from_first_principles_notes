# Transcript — "2. Walk the path of a true backend engineer"

Source: YouTube auto-generated (ASR) captions, `yt-dlp` json3 track, English.
Video: https://www.youtube.com/watch?v=3qFjZbFRSAU (Sriniously, 233s / 3:53, uploaded 2024-09-23)

**ASR quirks (noted once, not corrected inline in quotes below):**
- `impation` (1:41) — ASR mangling of "implementation" (the speaker is writing/saying "Implementation" on the board at this point).
- `goang` / `goine` (1:53, 2:35) — ASR mangling of "Golang" / "Go" (the programming language).
- `postgress` (2:39, 2:41) — "Postgres" (PostgreSQL).
- `postgress JS` (2:42) — "postgres.js" (a JavaScript/Node.js Postgres driver library).
- `PGX` (2:45) — correct as transcribed; the Go driver/toolkit for PostgreSQL.
- `playist` (2:22) — ASR rendering of "playlist" (dropped letter); left verbatim.
- Filler words and false starts are preserved as ASR produced them (e.g. run-on sentences, missing punctuation) since the source has no manual capitalization/punctuation.

Raw ASR line-breaks are preserved with their original `[m:ss]` timestamps below (each bracket is where a new caption cue started).

---

[0:00] now before we get to the meat of it I
[0:02] want you to know exactly what to expect
[0:04] from these videos and how to learn from
[0:07] them so let's get our expectations
[0:10] clear in this particular playlist which
[0:14] we are currently
[0:15] watching I want to tell everyone the
[0:17] story of backend engineering the
[0:19] philosophies behind it the big questions
[0:22] and the inner workings and the
[0:24] collaborations between different
[0:25] components and
[0:27] machines the narration will help you see
[0:29] the big picture of of a production grade
[0:30] back end and help you appreciate the
[0:34] concepts that are abstracted by the
[0:36] languages run times Frameworks and
[0:38] libraries that we use every day so let's
[0:42] write it down so this playlist is about
[0:46] the story
[0:49] and
[0:53] philosophy right and this is the first
[0:56] step towards being a backend engineer
[0:58] with language agnostic skills right
[1:01] skills which are Beyond Frameworks or or
[1:04] or any particular library that you use
[1:06] and work with every
[1:09] day once you have the foundations clear
[1:12] once you start to see the common
[1:13] patterns behind every backend
[1:15] application and understand the
[1:16] philosophies how the dots connect
[1:18] together now that is the best time to
[1:21] talk about
[1:23] implementations to see how all these
[1:25] principles come together to create a
[1:28] complete backend application
[1:30] and how all of them look and work in
[1:33] actual code so let's write it
[1:37] down
[1:41] impation and this is the point where we
[1:44] have to choose our language our
[1:46] ecosystem and at this point I am
[1:50] planning on releasing two versions one
[1:52] in nodejs and the second one in goang
[1:55] since those are the two languages that I
[1:58] have firsthand experience in that I work
[2:00] with every day now in this phase which
[2:05] will be again another
[2:07] playlist we will pick each principle and
[2:10] deep dive on it in that particular
[2:12] language and the surrounding ecosystem
[2:15] so in a way most videos of this playlist
[2:19] will have an Associated implementation
[2:22] specific video in the next playist right
[2:25] for example in one of the principles we
[2:27] will talk about databases and drivers
[2:29] and migration and all the concepts
[2:30] surrounding databases that backend
[2:33] Engineers deal with day to-day so the
[2:35] nodejs and goang playlist will have an
[2:37] implementation of that where we Deep
[2:39] dive on let's say postgress with the
[2:42] JavaScript driver postgress JS or the
[2:44] goine driver PGX and cover every single
[2:47] concept around
[2:49] that now in the third phase this is
[2:53] where everything comes together all our
[2:56] Concepts all our language specific deep
[2:58] Dives all our philosophies and now here
[3:01] we will build production grade projects
[3:02] from end to end with all the industry
[3:04] standards and best practices we will
[3:07] build quite a few of these projects
[3:08] which you can follow along if you want
[3:11] so let's write it
[3:13] down
[3:16] production
[3:18] level
[3:21] projects right by the end of this
[3:24] journey that is if you decide to take it
[3:26] and if you internalized everything and
[3:29] followed along with all the projects you
[3:31] should be safely able to call yourself a
[3:33] backend engineer and you should be able
[3:35] to go out there and build real systems
[3:38] systems that scale systems that start
[3:41] from zero users and scale to a million
[3:43] users systems that people can maintain
[3:46] over a long period of time so with those
[3:50] expectations let's start
