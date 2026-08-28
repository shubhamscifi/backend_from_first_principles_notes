# 23. Object Storage - Everything You Need to Know: Part -1

- **Video:** [23. Object Storage - Everything You Need to Know: Part -1](https://www.youtube.com/watch?v=Ie0TjKI9cDI)
- **Channel:** Sriniously
- **Duration:** 89:28 (5368s)
- **Uploaded:** 2026-08-26
- **Views (at capture time):** 9,013
- **Series:** "Backend from first principles" — video 24/25. **Part 1 of 2**, directly continued by "24. Object Storage - Everything You Need to Know: Part - 2" (see the `25_object_storage_part2` notes folder for the second half: multipart upload, large-file downloads, range requests, video seeking, and cost).

Per the video description: *"A comprehensive guide to object storage for backend engineers. Why it exists, what an object really is, and how a file actually gets from a browser into a bucket."* Topics listed: why the naive save-to-disk design breaks in production; the six problems object storage exists to solve; block storage vs. file systems vs. object storage; what an object is (key, value, system and user metadata); why folders are an illusion and how to design a key; the data plane and the metadata plane; eleven nines (replication vs. erasure coding); conditional writes (If-None-Match, If-Match, 412); and pre-signed URLs, POST policies, the two-phase upload flow, and CORS.

This talk is delivered on a dark-background digital whiteboard (hand-drawn-style diagrams, some with a "problem X of 6" progress indicator) with a small presenter webcam picture-in-picture in the top-right corner. The presenter never occludes the board — the PiP sits in its own corner — so every capture below is a direct, unobstructed frame of the board at its fullest point before the next topic. The talk is interspersed with real demos: AWS CLI (`aws s3api`) in a terminal, the AWS S3 console, a `btop` memory-usage demo, and a live browser page ("Uploader") exercising pre-signed URLs and POST policies via Chrome DevTools' Network panel.

See `transcript.md` for the full auto-caption transcript (with an ASR-quirks legend — most notably, the transcript spells **CORS** as "**course**" throughout, and "**naive**" as "**knife**") and the `images/` folder for all captured frames.

---

## Table of Contents

1. [Introduction](#1-introduction-000--051)
2. [The Naive Design: Save the File, Store the Path](#2-the-naive-design-save-the-file-store-the-path-051--354)
3. [Where It Breaks: Size, Memory, and the 4 GB Video](#3-where-it-breaks-size-memory-and-the-4-gb-video-354--651)
4. [Ephemeral Disks and Three Instances](#4-ephemeral-disks-and-three-instances-651--954)
5. [Why Object Storage Exists](#5-why-object-storage-exists-954--1039)
6. [Problem 1: The Disk Is Ephemeral](#6-problem-1-the-disk-is-ephemeral-1039--1350)
7. [Problem 2 (and 3): Horizontal Scaling and the Disk Ceiling](#7-problem-2-and-3-horizontal-scaling-and-the-disk-ceiling-1350--1805)
8. [Problem 4: Durability](#8-problem-4-durability-1805--2029)
9. [Problem 5 (and 6): Downloads Through Your Server, and No Transaction](#9-problem-5-and-6-downloads-through-your-server-and-no-transaction-2029--2503)
10. [Three Kinds of Storage: Block, File, Object](#10-three-kinds-of-storage-block-file-object-2503--3125)
11. [Object Storage: The Interface](#11-object-storage-the-interface-3125--3229)
12. [The Trade-offs, and What You Get Back](#12-the-trade-offs-and-what-you-get-back-3229--3806)
13. [What an Object Actually Is](#13-what-an-object-actually-is-3806--3946)
14. [Folders Are an Illusion](#14-folders-are-an-illusion-3946--4352)
15. [Designing the Key](#15-designing-the-key-4352--4912)
16. [Behind the Interface: The Two Planes](#16-behind-the-interface-the-two-planes-4912--5253)
17. [Eleven Nines and Erasure Coding](#17-eleven-nines-and-erasure-coding-5253--5937)
18. [The Metadata Plane](#18-the-metadata-plane-5937--6309)
19. [Conditional Writes: If-None-Match and If-Match](#19-conditional-writes-if-none-match-and-if-match-6309--7032)
20. [Getting the File In: Two Architectures](#20-getting-the-file-in-two-architectures-7032--7143)
21. [The Buffering Trap, and Streaming](#21-the-buffering-trap-and-streaming-7143--7535)
22. [The Ceiling You Cannot Stream Past](#22-the-ceiling-you-cannot-stream-past-7535--7642)
23. [Pre-signed URLs](#23-pre-signed-urls-7642--8054)
24. [The Hole in a Signed URL: POST Policies](#24-the-hole-in-a-signed-url-post-policies-8054--8442)
25. [The Two-Phase Flow: Telling Your Database](#25-the-two-phase-flow-telling-your-database-8442--8650)
26. [Cleanup: The Uploads That Never Finish](#26-cleanup-the-uploads-that-never-finish-8650--8821)
27. [CORS](#27-cors-8821--8928)
28. [Key Takeaways](#key-takeaways)

---

## 1. Introduction [0:00 – 0:51]

The presenter recaps the series so far: "You have built a back end and it works well on a lot of ends. It has authentication, it has database, it has your handlers, your services, your repositories" — everything covered so far in the "Backend from first principles" playlist. He then poses a "real life scenario": a new requirement arrives where users need to upload files, and for concreteness the example used throughout is a user updating their **profile picture**.

The stated plan for the episode: follow intuition first — build the "naive" version without knowing "the production grade way" — then discover where it breaks, and from there build up to what object storage actually is, why it exists, its trade-offs, how it works behind the scenes (down to how bytes are laid out on physical drives), and finally solve the file-upload problem the production way using **pre-signed URLs**. The video also previews topics for large files — multipart uploads, resumable uploads, download size, range requests, video seeking, and cost — which are covered in **Part 2**.

---

## 2. The Naive Design: Save the File, Store the Path [0:51 – 3:54]

Following pure intuition, "without knowing what is the production grade way," the obvious approach: the browser sends the file using **form data**; the server extracts it from the request and "you save it somewhere in your local file system," because the server is a physical system with its own storage — "a Linux file system" using something like ext4 in the wild. After saving, "the next obvious thing to do is record where we stored it" — save the file to disk, then record its path in the database, "and we are done." As the presenter puts it: "This is the most intuitive and naive way we can imagine of handling files in a typical back end" — and, as he immediately flags, "you have probably already guessed that this is the wrong way," but the video walks through it anyway to see exactly where and how it breaks.

He briefly notes that even the very next request after storing the file could already break — a point he returns to later — but defers the list of problems to be covered "one by one" rather than all at once.

![The naive "wrong way" — form data to local disk, path in the database](images/01_naive_design_wrong_way.jpg)
*[3:29] The full naive-design diagram: the browser sends `POST /upload` with the file to "your server" (handlers, services, repositories), which reads it back into "the file system" (an `x2f1c3e9.jpg` file icon) and separately writes a row into "the database" (`users.avatar_path` → `/home/app/uploads/x2f1c3e9.jpg`) — labeled in red "the wrong way," with "let's do it anyway" and a numbered list "the problems come one at a time" underneath.*

---

## 3. Where It Breaks: Size, Memory, and the 4 GB Video [3:54 – 6:51]

The first, simplest problem (deliberately not yet the "distributed systems" problems) is **file size**. Profile pictures are typically small — "somewhere from 300 KB to a max of 10 MB," or "15 MB to 20 MB" from "a very fancy mirrorless camera" — small enough that "everything fits into your servers memory and there is no traffic spike of any sort."

Then a new requirement arrives: **videos** — for a social-media feed, or a messaging feature — which "can be as small as a few megabytes or as big as a few gigabytes." Using the exact same pattern (form data → local disk → path in DB) for a video triggers the first real failure. Worked example: a user uploads a **4 GB video** to a server instance provisioned with **4 GB of total memory**. "Your framework, whatever you are using very helpfully reads that entire file into memory and hands it to you" — so the server runs out of memory, "the container gets killed instantly." Assuming production-grade auto-restart infrastructure (from earlier videos in the series), the container restarts — but "every file that was ever uploaded to this instance that you had stored in your local file system is gone completely. The profile pictures, the videos and everything is wiped clean," because container file systems are **ephemeral**: "the storage is not persistent and not permanent. It only lasts up to the point when the container is restarted."

Connecting to the earlier scaling videos: assume three instances were already scaled up last month to handle traffic. Files that survive the crash only exist on the instances they were originally uploaded to — the crashed-and-restarted instance "cannot access those files." Statistically, "one out of every three requests for a profile picture returns a 404 status not found error."

The root cause, as the presenter frames it: "It was because of one wrong assumption that we made which is that a file is something our application owns which is not true." A file has "a completely different shape" from the JSON data backends normally handle — different access pattern, different cost profile — and therefore needs "a completely different kind of storage system," which is the topic of the video: **object storage**.

![The 4 GB video kills the server instance](images/02_4gb_video_oom_kill.jpg)
*[5:59] `POST /upload` of a 4 GB video file into "your server" (one instance, "read the request body," "hold it in memory," "write it to the disk," "update the database") with a stick figure labeled "a lot happens the moment it lands" — the server has only 4 GB total memory to work with.*

---

## 4. Ephemeral Disks and Three Instances [6:51 – 9:54]

Expanding on ephemerality: if deploying with Docker/Kubernetes or "modern platform as a service providers like railway render," or serverless platforms like "versel netifi" (Vercel, Netlify), the application runs inside a container whose file system "only exists as long as the container exists" — every restart boots a new container instance from the same image, "and that is one of the reasons we call it as **stateless**." During a CI/CD deploy, the old container is killed and replaced by a new one built from the latest Docker image — and "this particular image, this docker image, it does not contain your users files," so every deploy wipes any files stored in the container's own file system.

The obvious partial fix familiar to anyone who knows Docker/Kubernetes is a **persistent volume** — "any storage that you attach to a container for this precise problem... the femoralness of the container. Not the problem of storing users files in the file system. That is not what it is for even though you can use it." Persistent volumes solve *that* problem, but "even if you are using persistent volumes it is still going to fail on problems two and three," covered next.

The concrete illustration: **three instances of your server behind a load balancer** (from the earlier scaling video). A user uploads a file, the load balancer routes it to instance 1 (still on local-disk storage), and 2 minutes later the same user requests the file back. If the load balancer uses **round robin**, the request now goes to instance 3 for the previous request went to instance 2 — but "instance three has no idea that this particular file that the user is requesting it exists," so it 404s. "The more you scale out... the worse it is going to get" — the odds of hitting the right instance are roughly one divided by the number of instances. Storing files on an instance's local disk "breaks the single most important property of a horizontally scalable server which is **statelessness**."

![Restarted container, three instances, no shared access](images/03_ephemeral_disk_three_instances.jpg)
*[7:58] "You scaled to three, last month" — three instance boxes (`instance 1` restarted/empty; `instance 2` holding `avatar.jpg` "no one else has it"; `instance 3` holding `clip.mp4` "no one else has it") — "so one request in three asks the wrong machine."*

---

## 5. Why Object Storage Exists [9:54 – 10:39]

A short framing pause before the list of problems: "if you don't know what exactly is the problem that it is solving, what exactly is the pain point it is fixing, then all the concepts that we are going to cover, they will mostly sound vague... theoretical." The presenter groups the motivation into a set of concrete problems to walk through one at a time.

![Why does object storage exist?](images/04_why_object_storage_exists.jpg)
*[10:28] "why does it exist? what problem does it solve? what pain is it fixing?" next to a bullseye/target diagram pointing to "object storage" at the center — framing the six problems that follow.*

---

## 6. Problem 1: The Disk Is Ephemeral [10:39 – 13:50]

Restating and formalizing Problem 1: the server's disk is ephemeral — "everything all the memory the primary memory secondary memory whatever you are storing inside the server that only lasts till you restart your container till the next restart." This applies whether deploying via Docker/Kubernetes or PaaS/serverless providers (Railway, Render, Vercel, Netlify, and others — noted as covered "in one of our previous videos"). A persistent volume is presented again as the Docker/Kubernetes-world partial fix for this specific problem — but "it is not about files: it is about surviving the restart," and "it does not survive problems two and three."

![Persistent volume survives a restart — but not Problems 2 and 3](images/05_persistent_volume.jpg)
*[13:48] "problem 1 of 6" progress indicator; a "restart" cycle (the container / your app / back up, brand new) attached to a green "persistent volume" cylinder, annotated "a persistent volume is storage you attach to the container. It is not about files: it is about surviving the restart. and for that one job it works" and "hold that thought. It does not survive problems two and three."*

---

## 7. Problem 2 (and 3): Horizontal Scaling and the Disk Ceiling [13:50 – 18:05]

**Problem 2 — horizontal scaling.** With three server instances behind a load balancer (referencing the earlier scaling video directly: "if you have watched the previous videos and your memory is still fresh"), a file uploaded to instance 1 is invisible to instances 2 and 3. Using a simple round-robin load-balancing algorithm, a later request for the same file can land on a different instance than the one holding it, returning 404. "The probability of hitting the correct instance out of all these instances depending on the algorithm the load balancer is using is more or less **one divided by number of instances**" — and this gets worse the more you scale out. Storing files on local disk "breaks the single most important property of a horizontally scalable server which is statelessness."

**Problem 3 — the disk has a fixed size (not separately named as a chapter, but covered here).** Growing disk capacity is a **vertical** operation, not horizontal — "you cannot keep adding more disks to your server. You just have to increase the capacity of your existing disks," which usually means downtime (disable the existing disk, increase size, reattach with data copied) and there is always "a maximum size of the disk that you can add depending on the cloud provider." Meanwhile, user-uploaded files are "pretty much the fastest growing data in almost every application" — worked example: "a thousand users uploading 100 MB each is going to be 100 GB a month of growth forever," since "the number of times people delete their files is far less than the times they upload."

![Round robin: 1/N chance of hitting the right instance](images/06_round_robin_1_over_n.jpg)
*[16:17] "problem 2 of 6" progress indicator; a row of numbered instance boxes (1 through 10) with a formula box "(N instances) = 1 / N" and example percentages for 3/6/10 instances underneath — "only this one has the file. the more you add, the worse it gets" — "it breaks the property the whole design rests on: statelessness."*

---

## 8. Problem 4: Durability [18:05 – 20:29]

A server has one disk, and disks fail — "power failure, some kind of hardware crash... even our personal laptops even their discs failed sometimes." A single disk failure destroys all files if it was the only copy. This motivates two distinct terms:
- **Availability** — "whether you can reach a particular piece of data right now."
- **Durability** — "whether your data still exists somewhere... If one copy of your data exists somewhere then we can call it durable."

The key distinction: "you can recover from an availability problem by waiting" — eventually the underlying issue resolves and the data becomes reachable again. "But you cannot say the same for a durability problem. You cannot recover from a durability problem. At least not by waiting because that data is gone." The only real solution to durability, "pretty much everywhere in our tech industry," is **replication** — keeping multiple copies elsewhere — which in turn requires checksums and background repair processes to detect and fix corruption: "a completely different engineering area... not something that you want to tackle or even think about when you're building your small to-do app."

![Availability vs. durability](images/07_availability_vs_durability.jpg)
*[19:37] "problem 4 of 6" progress indicator; two side-by-side boxes: "availability — can you reach it right now?" with "wait: slow, then fine again ✓", and "durability — does it still exist anywhere at all?" with "wait: still gone ✗" — captioned "a durability problem, you cannot. waiting does not bring it back."*

---

## 9. Problem 5 (and 6): Downloads Through Your Server, and No Transaction [20:29 – 25:03]

**Problem 5 — downloads go through your server too.** Serving a file back to a user also costs backend resources. Worked example: a 50 MB file, a mobile user on a 2 Mbps connection — the download takes roughly 3.5 minutes, and for that entire time one of the server's workers (a Go goroutine, a Node.js event-loop worker, or whatever concurrency primitive is in use) "is just sitting there... doing nothing but copying data, copying bytes very slowly to a internet deprived phone thousands of miles away." The server "is not built for that job" — it isn't a CDN, and in this role it behaves like "a very expensive very slow content delivery network with probably a 100 concurrent connection limit." This ties back to the earlier concurrency-video framing of **CPU-bound vs. IO-bound** work: CPU-bound means "using the CPU... doing some kind of processing," while IO-bound means sending/receiving data to or from a database, external API, external server, or file system — and "we don't like IO bound work. We should avoid it as much as we can if we can manage to do that."

**Problem 6 — no transaction between files and database rows (not given its own chapter marker, discussed here).** A file on disk and a row in the database are two independent systems with no shared transaction. If you write the file first and the DB insert then fails, "you have a file on your disk but you don't have a corresponding database row" — an orphan file that costs money but is inaccessible to users. If you insert the DB row first and the file write then fails, users get a row with an invalid path, resulting in a 500 or 404 depending on error handling. The presenter notes this problem "does not really go away when we start using the object storage. But it just becomes a little easier to solve" — and promises to return to a pattern for it later in the video (Part 2 covers this, per the description).

![CPU-bound vs. IO-bound](images/08_cpu_bound_vs_io_bound.jpg)
*[22:56] Two comparison boxes: "CPU bound" (a CPU-chip icon, "hashing, parsing, rendering, compressing") vs. "I/O bound" (a list icon, "to the database, to the disk, to another API, and waiting for all of them") — captioned "I/O bound: it is moving bytes, or waiting for them."*

---

## 10. Three Kinds of Storage: Block, File, Object [25:03 – 31:25]

Having established why the naive approach breaks at scale, the video steps back to ask what kinds of storage actually exist. "The answer is majorly three and each one of them has their own set of trade-offs."

**Block storage** gives "a raw array of fixed size blocks," typically "around 512 bytes or 4 KB each," each identified only by a block number — "at any point you can read or write to block number let's say 9 million... there is no concept of a file a name or a folder." Block storage is what underlies filesystems like ext4, and — on Windows — NTFS. This is what an SSD is, and what services like **Amazon EBS** (Elastic Block Storage) provide. It is the lowest-level interface and "usually the fastest" — latency "in microseconds" — which is why databases like Postgres or MySQL sit directly on top of it, keeping "some kind of direct interface between them and the block storage" to preserve that latency. The trade-off: the interface is too primitive to build an application on directly, and critically, "a block storage device can be attached to exactly one machine at a time" — it cannot be shared across machines.

**File storage** is one abstraction layer on top of block storage: it builds "hierarchy of things like directories or folders, files, paths, permissions or iodes" and, in return, gives "a very rich interface" — opening/closing files, seeking to an arbitrary byte offset, overwriting exactly four bytes in the middle of a file, atomically renaming a folder, locking a file, appending, and so on. These operations are collectively called **POSIX semantics** — POSIX being "just a standard... for operating systems" defining the operations a compliant OS should offer. This richness has costs requiring coordination: a **rename** must be fully atomic (no partial/corrupted in-between state), a **partial write** must be visible consistently (illustrated with the VS Code trick: an editor writes to a temporary file during edits and only replaces the real file — deleting the old and temp files — at save time, so readers never see a half-written file), and concurrent writers to the same file (e.g., a shared log file) need **locking**. "This property does not really scale across the network boundary across data centers across continents," which is exactly why network file systems like **NFS** exist (with their own trade-offs).

**Object storage** starts from the opposite question: not "how do we give the richest interface," but "what is the absolute minimum interface we can get away with" — so it can scale to "xabyte" (exabyte) scale, or "planet scale." That minimum interface is four operations: **put** an object with a name, **get** an object by its name, **delete** the object by its name, and **list** all names. "That's pretty much all of it."

![Block storage: raw numbered blocks, no files or folders](images/09_block_storage.jpg)
*[26:16] "read (9,000,000)" / "write (9,000,000, bytes)" boxes with red ✗ marks against "a file," "a name," "a folder," and an SSD icon below — "this is your SSD, and it is what EBS hands you."*

![File storage: built on top of block storage, POSIX interface](images/10_file_storage_posix.jpg)
*[28:06] "the file system" box sitting atop "block storage," listing what it builds on top ("directories, folders," "paths," "permissions, inodes") and, on the right, "and what you get back: open a file, seek to byte 5,000,000" — captioned "and hands you a rich interface in return."*

---

## 11. Object Storage: The Interface [31:25 – 32:29]

Object storage's four operations, spelled out directly: **PUT** an object with a name, **GET** an object by its name, **DELETE** the object by its name, **LIST** all names. As the presenter sums it up: "Four operations. That's everything that an object storage gives you when it comes to the interface."

![The four operations: PUT, GET, DELETE, LIST](images/11_four_operations_put_get_delete_list.jpg)
*[32:25] A four-row box: **PUT** — "an object, with a name"; **GET** — "an object, by its name"; **DELETE** — "the object, by its name"; **LIST** — "all the names."*

---

## 12. The Trade-offs, and What You Get Back [32:29 – 38:06]

**What you give up.** Objects cannot be modified in place — "you cannot update or append a file or technically an object" — because what's stored in object storage is called an **object**, not a file, precisely because a "file" implies features it doesn't offer. There is no **seek** and no **partial write**: to change one byte in the middle of a 1 GB object, "you need to download the whole 1GB file, make whatever changes that you want to make, then upload the whole 1GB file back with the same key," because objects are **immutable** — "they can only be replaced." There are **no real directories or folders** — object storage providers fake a folder feel using **prefixes**, which is "just an illusion" (elaborated in the next section, with a real AWS console screenshot). There is **no rename**: a rename means copying the whole object to a new name and deleting the old one, so "a rename costs you the complete size of the object." There is **no file locking**. And latency is not microseconds like block/file storage — it's "at least a few milliseconds or even tens of milliseconds," because "every single operation that you perform in object storage is an HTTP request... crossing a network boundary."

**What you get in return.** Since there's no in-place modification, "there is nothing to coordinate and because of that an entire class of distributed systems problem are completely eliminated." Since there's no hierarchy, "there is no tree to maintain, no tree to lock and no tree to rebalance." Every operation is "a self-contained HTTP request," so "any of the 10,000 servers spread across the whole world can serve any request" — the system "scales horizontally without any limit." Capacity is effectively infinite — "you never have to provision, you never have to resize, you just keep uploading your objects." Providers like Amazon S3 add a durability guarantee famously called **"11 9s"** (covered in detail later). And every object is "directly addressable via HTTP" — any HTTP-speaking system (browser, video player, mobile app) "can talk to... object storage without going through any servers in between."

As a closing footnote, the presenter generalizes: this exact set of trade-offs recurs across distributed systems generally — caching, stateless servers, immutable deployments — "almost every time you go to infinite scale... the tradeoff that comes with it is **mutability**. You have to give up mutability."

![AWS console: "Folders that do not exist"](images/12_aws_console_folders_illusion.jpg)
*[34:05] Real AWS S3 console screenshot browsing `bffp-ep23-demo` → `photos/` → `2026/`, next to a comparison: "what the console shows" — `photos/ videos/ as folders" — vs. "what S3 actually stores" — the flat key list `notes.txt`, `photos/2025/maya.jpg`, `photos/2026/ava.jpg`, `photos/2026/leo.jpg`, `videos/holiday.mp4` — captioned "because a key can contain a slash. that is the whole feature."*

---

## 13. What an Object Actually Is [38:06 – 39:46]

An object has four parts: a **key** — a string that is "the complete and entire identity of that object"; a **value** — "just an array of bytes... a blob of bytes, binary"; **system metadata** — size, last-modified time, content type, and the **ETag**; and **user metadata** — dynamic key-value pairs the user of the object storage can attach for their own purposes, e.g. an "uploaded by" field mapped to a user ID from your own database. Objects live inside a **bucket** — "a named container," not exactly a folder but "something that exists one level up of objects" — and the bucket name combined with the object's key "has to be globally unique" (e.g., across all of AWS for S3).

![Object structure: key, value, system metadata, user metadata](images/13_object_structure_key_value_metadata.jpg)
*[39:04] "one object" box: **key** (`uploads/2026/cat.png`), **value** (an array of bytes), **system metadata** (size, last modified, content type, etag), and **user metadata** (`uploaded by: u_...`) — captioned "record who uploaded it, and map it back to your database."*

---

## 14. Folders Are an Illusion [39:46 – 43:52]

"The biggest controversy or the biggest gotcha of object storage" is that there are no folders or directories at all: "there is no concept of folders or directories. It is just an illusion." When browsing an AWS console or a Cloudflare dashboard and seeing a folder like `uploads` containing `2026` containing an image, "this whole hierarchy is just an illusion just a lie which is created just to keep the interface a little more intuitive." What's actually stored is "just one object and its key is the whole string" — `uploads/2026/cat.png` — and the slashes "are just any character in a string that is just part of the name. They do not really have any special value."

Demonstrated via AWS CLI: putting one object with a slash-containing key, then viewing the dashboard shows "two folders" that the console "pretty much invented." A raw CLI listing shows what's actually there — one key, one string. Requesting a **prefix** with a **delimiter** produces a field called **`CommonPrefixes`** — the entire "folder" feature. The algorithm: for every key starting with the given prefix, look at the rest of the string; if it contains the delimiter, chop it there and report it once as a common prefix. "Folders are just a **group by algorithm** if you can imagine it on a string." This is why moving a "folder" inside a bucket is slow and costs money — there's no folder to move; each of the (say) 40,000 individual objects has to be copied to a new key and the old ones deleted. It's also why an **empty folder is impossible** — folders have no identity of their own — though it can be faked with a zero-byte object whose key ends in a slash.

![There are no folders — just one bucket of string keys](images/14_folders_are_illusion_tree.jpg)
*[40:24] "there are no folders, there are no directories, it is an illusion" next to a bucket tree showing `uploads/` → `2026/` → `cat.png` — the "folder" nesting the console displays for what is really one flat key.*

---

## 15. Designing the Key [43:52 – 49:12]

Since the key is the object's entire identity, the presenter lays out three rules for designing it well.

**Rule 1 (non-negotiable): never use the user-supplied file name as the key.** Three reasons: (1) **Collisions** — if two users upload the same-named file, "the second one will silently replace or destroy the first one's file," because the underlying operation is **PUT**, which (per the earlier HTTP video) replaces an entity wholesale — unlike POST, which always creates new — "it will just do the replacing silently," no error, no warning. (2) **Path traversal** — a file name can contain dots and other special characters that "can completely escape the prefix you thought you were writing into." (3) **Arbitrary bytes** — a user-supplied name can contain emoji, right-to-left override characters, null bytes, or anything else, which "can become a bug in your system." The fix: **generate the key yourself** (ideally something random) and store the original file name in your own database (optionally also in the object's user metadata) — only used again when someone needs to see the original name.

**Rule 2: put anything random at the front of the key, not the back.** Object storage "partitions the index by the key prefix," and it's "a huge sorted index." A common anti-pattern is a key like `uploads/<timestamp>/<id>` — every key written within the same hour shares the same time-based prefix, so "it will keep hitting the same index partition," i.e. a **hot partition**, which "typically ends up as... throwing 503 slowdown errors" under heavy traffic. The fix: put something **high-entropy** (very random — a UUID, a user ID, or hash prefix) early in the key, e.g. `user/tenant_id/uuid` instead of `date/user/file`. AWS has improved automatic partitioning significantly, so small-scale apps likely won't hit this — but "it costs you literally nothing to do it the right way from day one."

**Rule 3 (a personal recommendation): make the key carry the ownership.** With a key shaped like `tenant_id/user_id/object_id`, an authorization check "can just be a string comparison" done before ever touching the object storage or S3, and access policies can scope a set of credentials to exactly one prefix. With flat random UUIDs instead, "pretty much every authorization check that you need to do, it has to go through your database" — an extra network hop that the ownership-carrying key design avoids.

![Rule 2: random part at the front, not the back — avoiding hot partitions](images/15_designing_the_key_hot_partition.jpg)
*[47:03] "put the random part at the front, not the back" — an example key `uploads/2026-08-25-21/u_1193/file.jpg` with the annotation "every key this hour shares that prefix" and a diagram of the sorted index partitioned by key prefix (partition 1–4 boxes).*

---

## 16. Behind the Interface: The Two Planes [49:12 – 52:53]

Zooming into what happens when you send a PUT request with a 100 MB file. First, the request lands on "one of the thousands, thousands or millions stateless front-end nodes that is served by AWS S3," which authenticates it by recomputing the request signature (covered later, under pre-signed URLs). At this point, "the system splits into two completely separate problems" — one of object storage's most famous architectural ideas: the **metadata plane** and the **data plane**.

The **data plane**'s job is to take the raw bytes and "store them so that they survive... they don't die." It deals in "huge volumes but very simple operations — no complexity here." The **metadata plane**'s job is to remember that a given key in a given bucket maps to specific pieces of data in specific places. It handles "a very small volume" of data compared to the data plane, but "the number of operations are huge, countless" — and critically, it must be **strongly consistent and extremely fast**.

The presenter pauses to define the distributed-systems distinction: **strongly consistent** means "if one of the users made or uploaded a file to the storage system, then any other user doing a read operation or trying to fetch that same file is guaranteed to get a successful result even if they do it the very next second." **Eventually consistent** means there will be "some latency... some delay before another user can fetch it" — a gap between the latest write and the latest read.

Between the two, the metadata plane is "the harder engineering problem" — storing exabytes on drives has been "a solved problem for decades," but maintaining a strongly consistent, globally distributed, sorted index over trillions of keys where a single lookup takes just milliseconds "is a extremely hard problem to solve," one that "countless production systems... depend on" today.

![The metadata plane vs. the data plane](images/16_metadata_plane_vs_data_plane.jpg)
*[50:33] Two side-by-side boxes: "the metadata plane — which key lives where" and "the data plane — the bytes themselves," annotated "this split is the core idea of object storage" and "one keeps the bytes alive, the other remembers where they are."*

---

## 17. Eleven Nines and Erasure Coding [52:53 – 59:37]

*(Note on this boundary: the video's own chapter marker for this section is timestamped 56:34, but the erasure-coding explanation itself — replication cost, the 14+6 shard math, Reed-Solomon — is actually delivered starting at 52:53, right after the "two planes" framing and before the presenter circles back to explicitly name-drop "11 9s" at 56:35. The range below reflects where the topic genuinely starts talking, not the author's chapter label.)*

Since the data plane is the comparatively easy problem, it's covered first. The naive way to make data durable is **replication**: keep three copies on three different machines, ideally in three different failure domains, so a single failure can't take out all three. It works, but the cost is steep: "to store one pabyte of customer data, you have to buy 3 pabyte of drives" — almost 200% overhead, which "is almost billions of dollars" at scale.

To cut that cost, large providers use **erasure coding**. Take an object, split it into (e.g.) **14 shards**, and run a mathematical transformation — the **Reed-Solomon** algorithm — over them, producing **6 additional parity shards**, for **20 shards total**. Scatter those 20 shards across 20 different drives, racks, and power domains. The "magical property": *any* 14 of the 20 parts — regardless of which 14 — are enough to reconstruct the complete original object. Running the numbers: 20 shards for 14 shards of real data is about **1.43×** overhead, versus **3×** for full replication — "almost half the cost" — while tolerating **six** simultaneous failures instead of two. The cost paid instead is CPU (computing parity, plus extra reads on recovery) — "but the drives are more expensive when it comes to the overall cost as compared to CPU operations. So it's a pretty good trade."

This underlies AWS S3's famous **"11 9s"** durability promise — as transcribed, "**99.9999999%**" (note: this specific digit count is as spoken/auto-captioned; AWS's published figure is 99.999999999%, i.e. eleven nines) — meaning roughly that "if you store 10 million objects you should statistically expect to lose one of them once every 10,000 years."

Durability is explicitly **not the same as a backup**: the 11 9s protects against drives dying, "but they do not protect you against the actions you take." Deleting the wrong prefix, or a bug that overwrites objects, will be replicated and preserved just as durably and reliably as anything else — "if you delete your data you are not going to get it back." Mitigations mentioned: turning on **versioning** (an overwrite or delete creates a new version instead of destroying the old one), and setting up your own replication to a **second bucket in a different cloud account** (so a compromised credential doesn't expose both copies at once).

![Erasure coding: 14 data shards + 6 parity shards](images/17_erasure_coding_shards.jpg)
*[55:12] A grid of 20 shard boxes (14 green "shards of your object" + 6 orange "parity shards," labeled "Reed-Solomon: a classic piece of mathematics") — captioned "run Reed-Solomon over them and get 6 parity shards. twenty in total."*

---

## 18. The Metadata Plane [59:37 – 63:09]

Conceptually, the metadata plane is "just a huge sorted key value index" — imaginable as a distributed **B-tree** (balanced tree) — mapping bucket + key to shard locations, size, ETag, and content type. Because the index is partitioned by key range (tying back to the hot-partition discussion), running a **list** operation — typically paginated at around a thousand keys per call — is inherently a **range scan** over a distributed sorted index, "fundamentally very different and... more expensive than a straightforward lookup." This produces the chapter's central rule: **"never use a list operation. Never use a list method as part of the request path."** Your own database should be the index of what files exist for a user — the bucket is only where the bytes live.

This same property explains why there's **no atomic rename**: a rename would mean changing a key in the index while the data stays the same, but the key itself decides the partition — so it isn't just a metadata edit. It also explains why object storage can report an object's size instantly without touching a drive.

Historically, **S3 was eventually consistent**: uploading an object and immediately GETting it could return a 404, because the read could hit an index replica not yet updated — a behavior that led to old advice about retry loops and sleeps after upload. **Starting in December 2020**, this changed to **strong read-after-write consistency**: an upload returns 200, and a GET the very next second will succeed — making those old retry/sleep patterns obsolete.

![The metadata plane as a distributed B-tree](images/18_metadata_plane_btree_index.jpg)
*[60:22] A balanced-tree diagram labeled "a distributed balanced tree" mapping "bucket + key" down to "shard locations, size, etag, content type" — captioned "bucket plus key, mapped to the shards, the size, the ETag."*

---

## 19. Conditional Writes: If-None-Match and If-Match [63:09 – 70:32]

For "almost 20 years," object storage had no **compare-and-swap** behavior: a PUT always overwrote whatever existed at that key. If two processes wrote to the same key concurrently, one silently won and the other silently lost — "that is not a problem. But the problem is there was no way to detect the failure," no way to express "only write this if it does not already exist."

That changed in **2024**, when S3 added **conditional writes**. Sending a PUT with header **`If-None-Match: *`** means "create this object only if this key does not already exist" — if it does, the response is **412 Precondition Failed** instead of a silent overwrite. The **`If-Match: <etag>`** header expresses "replace the object only if its current content is still what I read" — useful for compare-and-swap: client A reads an object and its ETag, modifies it locally, then PUTs with `If-Match` set to the original ETag. If client B's write reached S3 first (updating the ETag), client A's PUT fails with 412 — protecting client B's write instead of it being silently lost.

This single feature is "a huge deal for distributed systems": it functions as a **distributed lock**, enabling leader election and giving databases a primitive for **write-ahead logs on top of S3** (mentioned as a source of "a lot of buzz... on Twitter"), because it guarantees exactly one writer wins, combined with S3's strong consistency. The immediate, simpler payoff for this video's running example: an upload can never silently corrupt an existing object, protecting against the earlier duplicate-key scenario.

Disclaimer: many providers claim to be **"S3 compatible,"** meaning they support the same protocol/API shape (e.g., **Cloudflare R2** — usable via the AWS SDK). But S3-compatible does *not* guarantee conditional-write support: **Backblaze B2**, "also a very famous consumer object storage provider," is S3-compatible but does **not** support conditional writes — so check the documentation before depending on this feature.

![AWS CLI demo: If-None-Match returns 200, then 412 on retry](images/19_conditional_write_cli_demo.jpg)
*[67:51] Terminal running `aws s3api put-object --bucket $B --key lock/leader --body me.txt --if-none-match "*"` twice: first run → **200 · an ETag**, "the key was free"; second run → **412 PreconditionFailed**, "If-None-Match did not hold" — captioned "the second: 412 precondition failed. the key was taken."*

---

## 20. Getting the File In: Two Architectures [70:32 – 71:43]

Turning to the actual question of how a file gets "from a user's laptop into your object storage into your S3 bucket." There are two architectures. The first — **through your server** — is the obvious one: the browser posts the file to your API, your backend receives it and forwards it to the bucket. This has real advantages: "your back end sees every bite [byte]," so it "can validate the content properly, scan it, compute the hash if it wants to, and it can reject it for any reason" before it reaches storage; authorization is just normal middleware, with no CORS configuration needed. For small files — "profile picture, CSV files, documents under a few megabytes" — this "can be fine," and "there is no objective way to say that this is a wrong pattern." But it has a hidden problem: **buffering**, covered next.

![Through-your-server upload: browser → API → S3 bucket](images/20_through_server_architecture.jpg)
*[71:30] `POST /upload` from "the browser" (`cat.png`, 2.4 MB) into "your server" (`PutObject`) into "your S3 bucket," annotated "your normal auth middleware," "no CORS to configure," and typical sizes on the right — "profile pictures: 200 KB, CSV exports: 2 MB, documents: a few MB."*

---

## 21. The Buffering Trap, and Streaming [71:43 – 75:35]

The hidden problem: calling something like `ParseMultipartForm` in Go, or a default body parser in a Node framework, reads "the entire file... into the memory into the RAM of your server." A 100 MB upload is 100 MB of memory — so **20 concurrent uploads** of 100 MB each "can easily exhaust the 2GB memory threshold" instantly, hitting the same container OOM-kill problem from the start of the video. Crucially, "the tricky part with this pattern is that while you are developing locally, it is not visible" — local testing uses small files, a fast connection, and a powerful dev machine ("more than 16 GB of RAM"), so nothing goes wrong until production traffic arrives.

The correct implementation: **stream the data** so the whole file is never held in memory at once — read from the request body in chunks and write those chunks directly to the storage client (e.g., the S3 SDK) as they arrive, so memory usage stays at "just one buffer... typically a few kilobytes regardless of how large the actual file is." In Go, this looks like using the multipart reader directly to get a part as a `Reader` and handing that reader straight to the uploader, without parsing the whole form first. As a general safety net regardless of language, always **wrap the request body in a size limit** before reading anything from it, so an oversized upload is cut off at the limit instead of being allowed to try.

**Demo:** two servers upload the same 500 MB file, monitored with `btop`. The **buffered** version's memory climbs as the body arrives, ending "about 500 megabytes more than it started with." The **streaming** version, same file, same ~6.5-second upload time, holds only a single chunk at a time — "the line barely moves." That's the entire difference between "holding the whole file into memory and just passing it through."

![btop: buffered upload's memory climbs vs. streaming stays flat](images/21_streaming_vs_buffered_btop_demo.jpg)
*[75:20] `btop` process monitor plus terminal output: "upload server: buffered / sending 500 MB… / server received 500 MB in 6.5s / peak cost: 510 MB above where it started," alongside "client › node upload.mjs streamed" — with side annotations "buffered +500 MB — every chunk, still held" vs. "holding it, or passing it through" — captioned "that is the difference between holding the file and passing it through."*

---

## 22. The Ceiling You Cannot Stream Past [75:35 – 76:42]

Even with streaming, some limits are structural and cannot be engineered around, because bandwidth itself becomes the bottleneck. A **load balancer** typically has an idle timeout of around **60 seconds** by default, which a slow mobile connection will most likely hit unless raised. A **reverse proxy** like Nginx ("EngineX" in the transcript) or Caddy has its own body size limit — Nginx is "pretty notorious for the **413** error," "request entity too large." And a **serverless function or API gateway** imposes "a hard payload cap of a few megabytes... that is something you cannot even raise." Conclusion: the through-your-server architecture "works in some scenarios if you're lucky with small files," but "it is not... production grade architecture" — which motivates the second architecture, pre-signed URLs.

*(No standalone image for this short section — it reuses the same browser → server → S3 reference diagram seen in Section 20, annotated in the video with the phrase "a reverse proxy has a body size limit of its own.")*

---

## 23. Pre-signed URLs [76:42 – 80:54]

The fix for all the through-server problems: **let the browser talk directly to the bucket**, so file bytes never touch your server. But production buckets are (and should be) **private** — making a bucket public "is a major security risk" — and you obviously can't hand your storage credentials to the browser. The need: give the browser permission to do "exactly one operation on exactly one key... for exactly the next 5 minutes without leaking any kind of credential." That's exactly what a **pre-signed URL** provides.

A pre-signed URL is a normal URL with extra query parameters: an algorithm, your access key ID, a timestamp, an expiry (in seconds), a list of which headers are covered, and a **signature** — an HMAC (keyed hash) computed over a string describing the request (method, bucket, key, expiry, etc.), hashed with your secret key. Flow: the browser sends a PUT to that URL; the storage service (S3) rebuilds the same string from the request, computes the HMAC with its own copy of the secret, and compares. Match → request passes through. If the browser changes even one character of the key or method, or uses the URL after expiry, the recomputed signature won't match and it's rejected. "The credential never leaves our server but the browser gets the capability to communicate with our bucket without any security risk."

**Demo:** a page asks the server for a signed URL, receiving back the algorithm, credential, date, an expiry of 60 seconds, the covered headers, and the signature. The PUT goes straight to the bucket's own domain (not the app server) in the Network panel, carrying no credentials, and returns 200. Waiting 60 seconds and resending the identical request returns **403 Forbidden** — the URL is dead. Changing a single character of the key while the URL is still "alive" also produces a signature mismatch and a 403.

![Anatomy of a pre-signed URL](images/22_presigned_url_anatomy.jpg)
*[78:19] Breakdown of a signed URL string (`https://cat-bucket.s3.amazonaws.com/u_1193/cat.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&...`) with each query parameter labeled — "the algorithm, the access key, the timestamp... which signing object."*

![Network panel: the signed PUT goes to the bucket, not the server](images/23_presigned_url_network_demo.jpg)
*[80:12] Chrome DevTools Network panel showing the actual demo requests: `sign-put?expires=60` (200, fetch), `avatar.png` (200, fetch — the signed URL params: X-Amz-Algorithm=AWS4-HMAC-SHA256, X-Amz-Credential, X-Amz-Date, X-Amz-Expires=60, X-Amz-SignedHeaders=host, X-Amz-Signature), plus the CORS preflight — and a result readout "200 stored, 415 KB, no credentials sent" — captioned "that PUT goes to the bucket, not to our server, and carries no credentials."*

---

## 24. The Hole in a Signed URL: POST Policies [80:54 – 84:42]

A bug hides in the plain pre-signed-URL design: nothing enforces the size of the body. "What is stopping the user from uploading a 5GB file" to a URL signed for a profile picture? "Nothing" — the signature covers method, bucket, and key, but not body size.

The fix: a **pre-signed POST with a policy**. Instead of signing a URL, you sign a small JSON **policy document** and hand the client a URL plus a set of form fields. The policy can enforce a **content-length-range** (a hard min/max size enforced by the object storage service itself — your server doesn't have to get involved), that the **content type** starts with e.g. `image/`, and that the **key** starts with a specific prefix (so a client "cannot write outside their folder"). Violating any condition means "the object storage itself rejects the whole request" with an entity-too-large-style error — "the data will never get stored." On the client side, two rules: the file field must be the **last field appended** in the form data, and you must **not** set `Content-Type` on the fetch call yourself — let the browser set the multipart boundary.

**Demo, round one (naive pre-signed PUT):** the page asks for a signed URL meant for a profile picture, but instead uploads a 300 MB file. The Network panel shows an actual PUT of 300 MB going straight into the bucket — accepted, 200, and the bucket now holds "314 million bytes from a URL that was signed for a profile picture," clearly wrong. **Round two (with policy):** the same 300 MB file now gets a **400 entity-too-large** response, and nothing is stored. A 415 KB image with the same policy succeeds, matching the size condition. Toggling an attempt to upload under a *different* user's prefix produces a **403**, with S3 reporting the exact condition that failed.

![The POST policy: size range, content type, key prefix](images/24_post_policy_conditions.jpg)
*[82:09] `POST` with fields attached, browser → server → private S3 bucket, with "the policy you sign" listing: `content-length-range` → `1 KB … 5 MB` ("the bucket enforces the size"), `starts-with $Content-Type` → `image/` ("only images get in") — captioned "so only images get in."*

![Demo: 400 entity-too-large, 204 valid upload, 403 wrong prefix](images/25_post_policy_demo_results.jpg)
*[84:28] The "Uploader" demo page (avatar.png 415 KB vs. movie.mkv 300 MB) with a "Pre-signed POST + policy" toggle for "another tenant's prefix," showing all four outcomes: **200** stored (naive PUT, the bucket now holds 314,572,800 bytes — the bug), **400** EntityTooLarge (300 MB against a 1 KB–5 MB policy), **204** stored (415 KB against the same policy — valid), **403** AccessDenied (key pointed at another tenant) — with the Network panel and a callout "400 — EntityTooLarge, nothing stored."*

---

## 25. The Two-Phase Flow: Telling Your Database [84:42 – 86:50]

If the browser uploads directly to the bucket, "how does the server know about it? It will never see the upload happen" — so how does the database learn what to store? The answer is a **two-phase flow**. **Phase 1:** the browser asks the backend for an upload; the backend authorizes and verifies the request, **generates the object's key beforehand**, and writes a database row with **status "pending"** (saving the key and any expected conditions/constraints) — "before any data moves from the client to the server, the database already has a record of the intent of the client with the identity of the object." It returns the pre-signed POST URL. **Phase 2:** the browser uploads directly to the bucket; once finished, it calls a completion API on the backend with the **upload ID** from phase one (not the key). The server then issues a **HEAD object** request to S3 — a metadata-only call that "does not really cost anything" — verifying the object exists, that its size is within the expected range, and that its content type matches. Once all conditions pass, the database status changes from "pending" to "completed"/"ready."

![The two-phase flow: authorize, generate key, write pending row, hand back the pre-signed POST](images/26_two_phase_upload_flow.jpg)
*[85:58] `POST /uploads` from the browser (cat.png, 400 KB) to "your server," returning "url + fields," with steps listed: **1** authorize the request, **2** generate the key, **3** write the row, status pending, **4** return the pre-signed POST — and "your server" writing into "the database" (`key u_1193/cat.png`, `status pending`) — captioned "then you hand back the pre-signed POST."*

---

## 26. Cleanup: The Uploads That Never Finish [86:50 – 88:21]

A logic hole remains in the two-phase design: some percentage of uploads will be **abandoned** — connection errors, a browser cut off from the network, a closed tab — "there can be hundreds of reasons why the file did not get uploaded or the file got uploaded but the completion API never got called," especially on slow or mobile networks. The fix: a **lifecycle rule** on the bucket that deletes anything under the "pending" prefix after **24 hours**, paired with a small background job (referencing an earlier video on background jobs) that scans pending rows older than 24 hours and marks them **expired**. This job matters because it keeps the database and the object storage from drifting apart — "your database is the source of truth for what files exist and the bucket is the source of truth for the actual data of the files" — and any time the two systems disagree, a background job is needed to reconcile them.

![Cleanup: 24-hour lifecycle rule and expiring pending rows](images/27_cleanup_background_job.jpg)
*[87:38] "your S3 bucket" (pending prefix, "expire after 24 h" yellow) and "the database" (`key s_1193/cat.png`, `status pending`) with a background-job arrow between them — captioned "anything older than 24 hours goes."*

---

## 27. CORS [88:21 – 89:28]

A final practical note (spelled "course" throughout the transcript, but meaning **CORS**): whenever a browser uploads directly to a *different* origin — S3, Cloudflare R2, Backblaze B2, or whatever object storage is in use — "it is a cross origin request. That's when [CORS] gets triggered." For that request to succeed, the bucket needs a **CORS configuration** that explicitly allows the front-end's origin, allows the **PUT** or **POST** method, and **exposes the ETag header** (needed for multipart uploads, covered "in the next section" — i.e., Part 2). Practical debugging tip: "if your upload works in curl in your terminal or in Postman but it fails in your browser," the cause is very likely CORS — check the bucket's CORS policy.

![CORS configuration JSON](images/28_cors_configuration.jpg)
*[88:58] A JSON CORS policy snippet: `{"AllowedOrigins": ["https://app.example.com"], "AllowedMethods": ["PUT", "POST"], "AllowedHeaders": ["*"], "ExposeHeaders": ["ETag"]}` next to "your site, exact" — captioned "the bucket needs a CORS configuration."*

---

## Key Takeaways

- **A file is not something your application owns.** It has a different shape, access pattern, and cost profile from the JSON your backend normally handles — treating it like a database row (saved to local disk, path stored in a column) breaks under memory pressure, horizontal scaling, disk growth, durability requirements, and download load.
- **Six problems motivate object storage:** (1) the container disk is ephemeral — wiped on every restart/redeploy; (2) horizontal scaling breaks because a file uploaded to one instance is invisible to the others (roughly a 1/N chance of hitting the right one); (3) disk capacity only grows vertically, with downtime and a hard ceiling, while user files are your fastest-growing data; (4) durability — a single disk *will* eventually die, and only replication (with checksums and repair) provides durability, which is different from availability; (5) serving downloads ties up backend workers doing IO-bound work your server isn't built for; (6) files and DB rows have no shared transaction, so orphaned files or dangling rows are possible on partial failure.
- **Three kinds of storage, three trade-offs.** Block storage (raw numbered blocks, microsecond latency, single-machine attach — what EBS and databases sit on) → File storage (POSIX-rich: seek, rename, locking, atomic partial writes — but coordination doesn't scale across a network) → Object storage (deliberately minimal: PUT/GET/DELETE/LIST only, millisecond-plus HTTP latency, but scales horizontally without limit).
- **An object = key (full identity string) + value (byte blob) + system metadata (size, last-modified, content-type, ETag) + user metadata (your own key-value pairs).** Objects are immutable — no in-place edits, no seek, no append, no rename (just copy + delete, at full object cost) — and they live inside a globally-unique-named bucket.
- **Folders are a lie.** A key like `uploads/2026/cat.png` is one flat string; "folders" in a console are just a group-by algorithm over a prefix + delimiter (`CommonPrefixes`). This is why moving a "folder" means copying and deleting every object individually, and why an empty folder is technically impossible (faked with a zero-byte, slash-terminated key).
- **Design the key deliberately:** never use the user's original filename (collisions via silent PUT overwrite, path traversal, arbitrary bytes) — generate your own key instead; put high-entropy data early in the key to avoid hot-partition slowdowns; and consider baking ownership (`tenant/user/object`) into the key so authorization can be a string comparison instead of a database round trip.
- **Behind the scenes, object storage splits into a data plane** (huge volumes, simple durability job) **and a metadata plane** (small volume, huge operation count, must be strongly consistent and fast) — the metadata plane, a distributed sorted index (imaginable as a B-tree), is the genuinely hard engineering problem. Never put a `list` operation on your request path — your own database should index what files exist.
- **Durability at scale uses erasure coding, not just replication.** 14 data shards + 6 Reed-Solomon parity shards (any 14 of 20 reconstruct the object) costs ~1.43× versus 3× for triple replication, while tolerating more simultaneous failures. "11 9s" durability is not a backup — it protects against drive failure, not against your own delete/overwrite mistakes; use versioning and a separate-account replica bucket for that.
- **Conditional writes (`If-None-Match: *`, `If-Match: <etag>`), added to S3 in 2024, are a big deal** — they turn object storage into a distributed compare-and-swap primitive (a 412 response signals a lost race), enabling distributed locks, leader election, and even write-ahead logs on S3. "S3-compatible" does not imply conditional-write support (Backblaze B2 lacks it; Cloudflare R2 has it).
- **Two upload architectures exist: through your server, or pre-signed URLs direct to the bucket.** Through-your-server is fine for small files but risks buffering the entire file into memory (stream in chunks instead, and always cap body size) and eventually hits hard ceilings (load-balancer idle timeout, reverse-proxy body limits, serverless payload caps) no amount of streaming can avoid.
- **Pre-signed URLs let the browser talk to the bucket directly**, using a time-limited HMAC signature over the request — but a plain signed PUT doesn't cap body size, so production systems use a **pre-signed POST with a policy** (size range, content-type, key-prefix conditions enforced by the storage service itself). A **two-phase flow** (pending DB row → direct upload → completion call → HEAD-object verification) is how the backend learns about an upload it never saw, and a 24-hour lifecycle rule plus background job cleans up abandoned "pending" uploads. Don't forget **CORS** — a cross-origin PUT/POST needs the bucket to explicitly allow your origin, method, and (for multipart) the ETag header.

---

*Method footer: notes assembled from YouTube auto-captions + chapter markers (yt-dlp), cross-checked against storyboard sprite sheets (frame-diff / brightness inspection across ~10s-spaced strips) to locate each board state, then captured at native 1920×1080 by downloading the source stream (format 299, 1080p60) and extracting exact frames locally with PyAV — no browser session or compositing needed, since the presenter's webcam PiP never occludes the board.*
