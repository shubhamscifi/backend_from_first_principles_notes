# 24. Object Storage — Everything You Need to Know: Part 2

- **Video:** [24. Object Storage - Everything You Need to Know: Part - 2](https://www.youtube.com/watch?v=iWrVCxexUWY)
- **Channel:** Sriniously
- **Duration:** 49:37 (2977s)
- **Uploaded:** 2026-08-27
- **Series:** "Backend from first principles" — video 25/25 (final video). **Part 2 of 2**, directly continuing from video 24, "Object Storage — Everything You Need to Know: Part 1" (see the `24_object_storage_part1` notes folder for the first half: buckets, keys, metadata vs. data plane, durability/erasure coding, small-file uploads, pre-signed PUT/POST).
- **Topic:** Large-file handling in object storage — why a single PUT breaks, multipart upload end to end, pre-signed URLs combined with multipart, downloads without proxying through your backend, range requests, segmented video streaming, and the cost model.

Per the video description: *"A comprehensive guide to large files in object storage, for backend engineers. Why one PUT stops working, how multipart upload actually works, and how bytes get back out without going through your server."*

This talk is presenter-narrated over a slide deck (dark background, hand-drawn-style diagrams with a small presenter webcam in the top-right corner) interspersed with real terminal/browser demos (AWS CLI, curl against a local MinIO instance, and a live 2 GB upload page). See `transcript.md` for the full ASR transcript and a list of known ASR mis-transcriptions (e.g. "menu" = MinIO, "bite" = byte, "course" = CORS, "resign" = pre-sign, "abot" = abort).

---

## 1. Why a single PUT stops working [0:00 – 4:30]

Everything covered in Part 1 works great for a few hundred megabytes. For large files, a single PUT request breaks down for four separate reasons.

**Reason 1 — hard limit.** A single PUT/upload request cannot exceed 5 GB, and this is not a spec or backend limitation: *"this condition is not enforced by any specification or your back end. It is enforced by the API itself by the object storage itself."* Any product accepting large files — big videos, CAD files, database dumps, wedding or drone footage — is architecturally required to do something other than a plain PUT.

**Reason 2 — all or nothing.** A single PUT is atomic: if you've uploaded 4.8 GB of a 5 GB file and the Wi-Fi blinks (e.g. switching from main to backup power), the whole upload is cancelled. *"There is no resume button there and the next time you attempt it again starts from zero."* On a real consumer/mobile connection (as opposed to a 100–200 Mbps professional Wi-Fi line), a transfer can take 20–30 minutes, and a network glitch somewhere in that window is common — so the whole upload restarts from scratch.

**Reason 3 — throughput.** *"A single TCP connection it cannot saturate a network link which means that the throughput is is limited. It is bounded roughly by the window size divided by the roundtrip time,"* and it's extremely sensitive to packet loss — one lost packet collapses the congestion window, which then has to climb back up. So even on a 200 Mbit or 500 Mbit connection, a single-stream upload might stay stuck around 30 Mbit. The fix lives at the network level: more parallel connections, each with its own congestion window, so one stalling stream doesn't affect the others. This is exactly how download managers like Internet Download Manager or Free Download Manager get their speed boost: *"they do not really affect your network speed. What they do is they open eight different connections for the same thing and they start downloading in parallel."*

**Reason 4 — user experience.** A single PUT gives rough, imprecise progress, with no ability to pause and no ability to survive a network error or a closed tab.

These four reasons together motivate **multipart upload**.

![Reason 2: all-or-nothing upload cancellation](images/01_reason2_all_or_nothing.jpg)
*[1:49] "reason 2 — all or nothing": a PUT of wedding.mp4 (5 GB) cancels partway through with no resume button; the next attempt starts again at zero.*

![Reason 3: throughput and parallel TCP streams](images/02_reason3_throughput_parallel_streams.jpg)
*[3:39] "reason 3 — throughput": one TCP connection between client and bucket vs. many parallel streams, each with its own congestion window — "one stalls and the rest do not care."*

## 2. Multipart upload: the three calls [4:30 – 8:16]

The whole multipart protocol is three calls.

**Step 1 — Create Multipart Upload.** You tell the service the bucket, key, and content type; it returns an **upload ID**. The upload ID is a staging area — *"if you have used git you will know what staging means which is it is not yet committed and you have some dirty changes in the area"* that you can discard if you want. At this point nothing exists at the key: *"if someone does a get call, if someone tries to fetch that particular key, that particular object, they are going to get a 404 not found error because it is still in the staging area."*

**Step 2 — Upload Part.** Once per chunk, you send the upload ID, a part number, and the bytes. Critically, *"all of these are completely independent HTTP requests and because of that they can go in parallel and they can go in any order"* — part 7 can arrive before part 2, with no ordering constraint, and each part can be retried individually on failure without touching the others. Each successful part returns an **ETag**, which must be kept — it's needed at the end.

**Step 3 — Complete Multipart Upload.** You send the upload ID plus the complete list of part numbers and their ETags, in order. The service combines them into one object. The surprising part: *"it does not matter how many chunks there are how large the final object is... even if for a 50GB object this whole call... it is still the same time which means it is very fast. It does not depend on the size of the object... because the service... it is not really physically combining all the 50 GB of data."* Instead: *"What it does it records that this object it consists of all these parts in this order... it records the structure of that object instead of actually combining the data."* This is the metadata plane vs. data plane distinction from Part 1 in action — completion is a metadata-only operation.

(A fourth call, Abort Multipart Upload, is covered in the next section.)

![Create multipart upload / staging area](images/03_create_multipart_staging_area.jpg)
*[5:28] The bucket holds wedding/reception.mp4; the staging area (dashed grid) is where uploaded parts accumulate before the object exists.*

## 3. Choosing the part size, and the 10,000-part cap [8:16 – 11:45]

There is a hard cap: **10,000 parts maximum** per multipart upload. This makes the part size a critical decision. If you default to something like 5 MB per part, `5 MB × 10,000 = 50 GB` is the largest file you can ever upload with that setting — *"by mistake if you choose 5 MB and you start uploading a 60 GB file using multipart upload then your upload will fail exactly at the part 10,000... after 50 GB has been transferred, which is a very expensive operation."*

The correct approach is to compute the part size dynamically: *"take the whole file size and divide it by the 10,000 and whatever number you get, that is"* the minimum part size needed. But pure dynamic sizing is wrong for small files (it would force absurdly tiny parts). So the rule is: pick a **default floor** (the presenter uses 16–32 MB) and use **whichever is larger** — the default, or `file size / 10,000`. A 16–32 MB floor handles files up to 160–320 GB without ever hitting the formula.

Why not just always use huge parts? Because part size is your **retry granularity** — *"if a single part fails you have to of course retry the whole part you have to resend the whole thing with a new request."* A 500 MB part failing on a mobile connection is expensive to retry; a 16–32 MB part is cheap. *"16 to somewhere around 64 as max is the perfect sweet spot."*

The formula, worked through three examples on screen: `part size = max(your default, file size / 10,000)`.
| File | Formula says | Default says | You use |
|---|---|---|---|
| 4 MB | 0.0004 MB | 16 MB | 16 MB — a small file needs one part, not ten thousand |
| 3 GB | 0.3 MB | 16 MB | 16 MB — the default wins here |
| 600 GB | 63 MB | 16 MB | 63 MB — the formula wins here |

![Naive default part size hitting the 10,000-part cap](images/04_naive_part_size_10k_cap.jpg)
*[9:07] "5 MB parts, a 60 GB file" — illustrates why a fixed 5 MB default fails against the 10,000-part hard cap.*

![Dynamic part-size formula](images/05_dynamic_part_size_formula.jpg)
*[10:20] part size = max(your default, file size / 10,000), worked through 4 MB / 3 GB / 600 GB examples — "take whichever is larger."*

## 4. The ETag trap on multipart objects [11:45 – 13:41]

For a normal single PUT, the ETag is the MD5 hash of the file's contents, so a common (reasonable) integrity check is: hash the file locally, compare to the returned ETag. This breaks for multipart uploads. There, the ETag is *"the hash the MD5 hash of each [part's] MD5 hash and then a hyphen and then the number of parts. So if you check the e tag of a multiart upload you'll see something like -42 in the end."* It is **not** the MD5 of your file — do not use it for end-to-end integrity checks on multipart objects.

For real integrity checking, there is a separate **checksum feature**: modern object storage SDKs (e.g. current AWS S3 SDKs) can compute a per-part checksum (CRC32C or SHA-256) and let you request a full-object checksum that the service verifies for you. Alternatively — and this is what the presenter usually does — *"compute your own SHA 256 hash of the file on the client, send it as user metadata, and verify it in a background job after upload."* Doing this also gives you deduplication for free, since a repeated upload will hash to the same value.

![The ETag trap: hashes of hashes, then a hyphenated part count](images/06_etag_trap_multipart.jpg)
*[12:46] Each part's MD5 (5 example hashes shown) is itself hashed, then joined with a hyphen and the part count, e.g. `727e87bcc6fe21b02edbc1bf938d58b0-5` — not the MD5 of the file.*

## 5. Abandoned uploads: the storage you pay for and cannot see [13:41 – 16:24]

If a multipart upload fails halfway — say 300 parts of ~32 MB each (roughly 10 GB) uploaded, then the user closes the tab and neither Complete nor Abort is ever called — that ~10 GB stays stored and *"you will be still bill[ed] for them every month forever even though you cannot see them."* Why invisible: *"they don't really show up when you do the bucket listing... why because the object itself[,] the list tries to find the objects and since these are multipart uploads the object does not exist yet"* — it's not an object as far as the LIST API is concerned.

Live demo on the presenter's own bucket: the console shows *"one object in it. A 184 [megabytes] object."* But running the AWS CLI command to list all multipart uploads that were started but never finished (`list-multipart-uploads`) reveals **three** abandoned uploads, initiated days ago, with parts already pushed totaling around 460 MB — none of which appear in the listing API or the console, yet all still billed.

**Fix:** add a **lifecycle rule** that aborts/cancels any incomplete multipart upload after **7 days**. This should be configured on every production bucket from day one, before writing any feature code — *"7 days is a very good balance, a very good default. It does not really cost you anything and it permanently... closes a leak."*

![Abandoned uploads still billed](images/07_abandoned_uploads_terminal_demo.jpg)
*[15:20] Terminal: `aws s3api list-objects-v2` shows one visible object (184 MB), while `aws s3api list-multipart-uploads` reveals three abandoned uploads (backup.tar.gz, big-video.mp4, dataset.parquet) initiated days ago — invisible to any listing, but still billed.*

## 6. Pre-signed URLs and multipart, the full architecture [16:24 – 19:21]

Combining pre-signed URLs (Part 1) with multipart upload gives the architecture actually used in production for large browser uploads:

1. **Browser → backend:** `post/uploads/init` (i.e. `POST /uploads/init`) with the file name, size, and type.
2. **Backend:** runs auth/authorization, computes the ideal part size (default vs. dynamic, whichever is larger — Section 3), calls Create Multipart Upload, inserts a database row with status `pending`, and pre-signs a URL for each part.
3. **Backend → browser:** returns the upload ID, the part size, and all the part URLs.
4. **Browser → bucket:** starts *n* parallel PUT requests directly to the bucket, where *n* is the ideal concurrency (around four to six).
5. **Browser → backend:** `post/upload/complete` (i.e. `POST /upload/complete`) with the upload ID and an array of `{part number, ETag}` for every part.
6. **Backend → bucket:** calls Complete Multipart Upload, then does a **HEAD object** call to verify the content type, size, and part count match what the browser claimed.
7. **Backend:** flips the DB row from `pending` to `completed`/`ready`, and — in a queue-based architecture — emits an event (e.g. `file.uploaded`) for audit logging and/or sends a confirmation over WebSocket to the frontend.

![Full pre-signed-multipart architecture](images/08_presigned_multipart_architecture.jpg)
*[18:15] `POST /uploads/complete`: the browser (all parts uploaded) → your backend (authorize, compute part size, CreateMultipartUpload) → the bucket, alongside the per-upload-id part/ETag table and the database row (id, key, status: pending).*

## 7. Four implementation notes, and resumable uploads [19:21 – 22:28]

Four practical notes on the architecture above:

1. **Don't pre-sign 10,000 URLs up front** if that's how many parts the file needs. Instead, *"pre-sign in batches of maybe a 100 as the browser works through them... otherwise your response for the init API call... it will become a few megabytes of JSON."*
2. **Concurrency of four to six** parallel PUT requests from browser to bucket is the sweet spot; push beyond that and *"you might encounter issues... where you are fighting for the same bandwidth between different devices of the network or different processes."*
3. **The browser can read a slice of a file without loading the whole thing.** A JavaScript `File` object's `.slice()` method returns a **lazy** `Blob` — *"it is not loaded up front. It is only loaded into memory when it is required."* So memory usage tracks part size × concurrency, not the whole file size.
4. **Expose the ETag response header in your bucket's CORS config** (referred to in the audio as the "course" config) — otherwise the browser's JavaScript cannot read the ETag from the response, and the upload can never be completed. This is the CORS point flagged at the end of Part 1.

With this architecture in place, **resumable uploads come for free**. If the page is refreshed, the client asks the backend whether there's an upload already in progress for this file; the backend looks up the pending DB row and calls **ListParts** again with the upload ID to find out exactly which parts the bucket already has staged. It then returns fresh pre-signed URLs only for the missing parts (the ones killed by the refresh or the closed tab), and the client resumes from that point — e.g. from part 341 — instead of starting from zero.

![Concurrency: four to six parallel PUTs](images/09_concurrency_4_to_6.jpg)
*[20:04] Bar chart of parallel PUT throughput across concurrency levels 1–20; the tallest bars sit at 4 and 6 — "four to six, that is the balance."*

![Resumable upload: ListParts against the bucket](images/10_resumable_upload_listparts.jpg)
*[21:54] Page refreshed → the browser asks the backend, which looks up the DB row and calls ListParts to find out which parts the bucket already has.*

## 8. Demo: a 2 GB upload, 125 parts, five at a time [22:28 – 25:01]

Same upload page, now with a 2 GB file. This time the server doesn't sign one URL — it starts a multipart upload with a plan: **part size 16 MB**, **125 total parts**, and a browser-side concurrency of **five at a time**.

The demo shows a grid where every square is one part: gray means waiting, blinking blue means in-flight (currently uploading — five blink at once), and green means already uploaded. The progress bar is derived from combining the counts of in-flight, completed, and waiting parts, giving a continuous progress indicator instead of a glitchy one. The network panel shows roughly 125 separate PUT requests, one per part, *"all... going straight into the bucket's own domain. They are not going to our back end."* The displayed rate and ETA are computed client-side from the parts that have already finished and those still waiting — not supplied by the server — which is why the numbers stay stable instead of jumping around. Once the last part lands, the browser sends **one more request** — the complete call — to the backend API (not S3) with the list of parts and their ETags.

![Demo: 2 GB / 125-part multipart upload in progress](images/11_demo_2gb_upload_grid.jpg)
*[24:20] Browser devtools: the 125-part grid (green = done, blue = in flight, gray = waiting) alongside the Network panel showing individual PUT requests straight to the bucket's own domain; "125 parts of 16 MB, 5 in flight."*

## 9. Downloads: never proxy them through your server [25:01 – 27:46]

Downloads matter more than uploads in raw traffic terms — *"the number of times browsers or apps fetch files is far greater than the number of times they upload."* The same rule from uploads matters even more here: **do not relay or proxy your downloads through your backend.** If a handler does a GetObject call and then copies the bytes to the response, *"every download... consumes... keeps busy one of your servers workers — either your go routine, either your event loop, or something like that — for the entire download duration."* On top of that, *"we pay for bandwidth[,] we don't just pay for our CPU cycles or memory"* — virtually every cloud provider or PaaS charges for bandwidth. Proxied downloads are also slower than the alternative: a CDN with caching has zero bandwidth cost for you (data never crosses your server) and is faster, because *"CDN servers are usually spread across the whole world in every region in every country as compared to a server which is maybe in a particular region or two [or] three different regions."*

The rule of thumb: whatever data leaves the bucket should go directly from the bucket or the CDN — never relayed through your own server.

![A server tied up per download](images/12_never_proxy_downloads_worker_tied_up.jpg)
*[26:10] "your server" holds a pool of workers (goroutine / event-loop turn / thread) — one gets occupied for the full duration of every proxied download.*

## 10. Pattern 1: a public bucket, or a CDN in front of a private one [27:46 – 29:03]

If the content being requested is **objectively public** — website images, a CSS bundle, a JS bundle, product images meant for anyone to see, with no privacy concerns — then either make the bucket public, or (better) make the bucket private and put a CDN in front of it, letting only the CDN read the bucket. Set a very long cache-control header, and use a **content-addressed key** — the key is the hash of the content — so the URL automatically changes whenever the content changes, with no cache invalidation to worry about. *"This is going to be the cheapest and the fastest option that is available to you"* and is used very widely.

![Pattern 1: objectively public content](images/13_pattern1_public_bucket_cdn.jpg)
*[27:45] "pattern 1 — objectively public content": your site images, the CSS bundle, and the JS bundle sit behind a public bucket or a CDN.*

## 11. Pattern 2: pre-signed GET, and why it kills your cache [29:03 – 32:51]

Pattern 2 mirrors pre-signed PUT but for reads. The browser asks the backend, the backend checks whether the user has access to this particular object, and — if allowed — returns a pre-signed GET URL, valid for around 5 to 15 minutes.

The catch: *"a pre-signed URL[] contains a timestamp and a signature. So every time a user requests the same file they get a different URL,"* which means that from the CDN's point of view *"every request that you are making... it is a different resource, it is [for] a different object,"* so *"your cache hit rate... is going to be zero."* You've put a CDN in front of your bucket purely for caching, and it can't cache anything — you're still paying full egress.

Two fixes:
- **Cheap fix:** change what you sign. Instead of "valid for the next 15 minutes from now," sign the URL as valid until the top of the next hour, so every user requesting the file within that hour gets the identical URL and the CDN can cache it. You trade some expiry precision for a much better cache ratio.
- **Proper fix, at scale:** use the **CDN's own signed URLs or signed cookies**, so the authorization check happens at the **edge** — *"the small servers that are spread across the whole world that sit at every network node"* — instead of your backend, and the CDN has full control over caching. Signed cookies are especially convenient for video, where a single playback session pulls hundreds or thousands of segment files; signing every one of those through your backend would be far more expensive than letting the CDN handle it.

![Pattern 2: the pre-signed GET](images/14_pattern2_presigned_get.jpg)
*[29:12] "pattern 2 — the presigned GET": presigned PUT (browser writes one object, you never see the bytes) vs. presigned GET (browser reads one object, you never serve the bytes) — "it is the presigned PUT, turned around."*

![Pre-signed GET kills the cache](images/15_presigned_get_cache_kill.jpg)
*[30:20] Three requests for the same object (wedding/reception.mp4) each carry a different `X-Amz-Signature` and thus a new URL — "to the CDN these are three different objects, so it caches all three, and serves none of them twice."*

## 12. Range requests: 206, Content-Range and 416 [32:51 – 34:46]

Range requests let the client say: don't send me the whole thing, send me the bytes from, say, 1 million to 3 million. The server responds with **status 206** (*"which means partial content as per the HTTP semantics"*) and a **Content-Range** header stating exactly which bytes these are and the total size. If the requested range is invalid or nonsensical, the response is **status 416**, Range Not Satisfiable. This is HTTP semantics, not something invented by object storage — but because object storage's entire interface is HTTP (one of the reasons it's so powerful, per Part 1), native object storage supports the very same range mechanism for serving partial objects.

![Range request: 206 Partial Content](images/16_range_requests_206.jpg)
*[33:10] A 4.6 GB file (reception.mp4) with a highlighted 2 MB window; `Range: bytes=1000000-3000000` — "the rest is never sent, and never paid for."*

## 13. What ranges unlock: seeking, resuming, parallel downloads [34:46 – 37:11]

Combining HTTP's range capability with object storage's native support for it unlocks several things:

- **Seeking:** drag a video's scrubber from 0:00 to the 30-minute mark, and the browser does not download the skipped 30 minutes. It reads the file's index, calculates roughly which byte offset corresponds to the 30-minute mark, and starts a range request from that byte; the request reaches the CDN, which sends the bytes from there, and playback starts instantly.
- **Resumable downloads:** the same mechanism download managers use. If a download stalls at byte 400 million because the connection dropped, on reconnect the client re-requests starting from byte 400 million — *"the exact point where it stopped"* — using a range header.
- **Parallel downloads:** open six different connections for the same object, each handling a different byte range — the same trick download managers use to boost speed without touching the physical connection itself.

![Seeking via byte-offset range requests](images/17_seeking_byte_offset.jpg)
*[36:00] Scrubber dragged to 30:00 on a 4.6 GB file → "30:00 is byte 1,852,204,800" → `Range: bytes=1852204800-` — "the CDN sends from that byte, and it plays straight away... the skipped 30 minutes were never fetched, and never paid for."*

## 14. Demo: range requests against MinIO [37:11 – 39:04]

A terminal demo against a local Docker-hosted **MinIO** instance (the focus is the client↔object-storage interaction, not MinIO specifically):

- `curl` for the first 100 bytes returns **status 206**, with headers `Accept-Ranges: bytes`, `Content-Length: 100`, `Content-Range: bytes 0-99/524288000`, `Content-Type: application/octet-stream`, and an ETag carrying the multipart hyphen-suffix format.
- `curl` for the first 8 bytes piped into a hex-dump tool (`xxd`) reveals a **PNG file header** (`8950 4e47 0d0a 1a0a`) — *"we know that this file is a PNG file without downloading the whole PNG."*
- Resuming: a large download started with `curl --limit-rate 20M -o big.bin`, killed partway, resumes with `curl -C - --limit-rate 20M -o big.bin`. The `-C -` flag makes curl ask only for the missing range, MinIO serves exactly that range, and the download continues instead of restarting from scratch.

![Range demo against MinIO: 206, the PNG header, and resume](images/18_range_demo_curl_minio.jpg)
*[38:40] `curl -r 0-99` → 206 Partial Content headers; `curl -r 0-7 | xxd` → the 8-byte PNG signature; `curl -C - --limit-rate 20M -o big.bin` — "resume: it asks for the range it is missing, and continues."*

## 15. Segmented streaming, HLS and DASH [39:04 – 41:40]

Progressive range-based downloads work well up to a point, but there is exactly **one version of the file** — the same 4.6 GB stream would be served to a fibre line and to a phone in a train tunnel alike. Real streaming platforms (Netflix, YouTube, Amazon Video, Hotstar, etc.) don't serve the same file to everyone: they detect connection quality and serve either a small low-quality file or a 4K file. The technique is **segmented streaming**, using formats like **HLS** or **DASH**.

The pipeline: **transcode** the original file into multiple quality renditions, **chop** each rendition into segments of a few seconds, and write a **manifest** file recording the mappings. On the client, the video player fetches the manifest first, then fetches segments one at a time; between fetches it measures how long the last segment took to download and decides whether to step up to a higher-quality segment or drop down — this is **adaptive bit rate (ABR)**.

![Segmented streaming: quality ladder and manifest](images/19_segmented_streaming_hls_dash.jpg)
*[41:00] A quality/segment grid — 1080p (5.0 Mbps), 720p (2.0 Mbps), 480p (1.2 Mbps), 240p (0.4 Mbps) — alongside "the manifest" listing seg1.ts / seg2.ts per rendition, "and times itself while it does."*

## 16. What changes on the storage side (nothing) [41:40 – 43:18]

The key point of segmented streaming: *"nothing really changes from your object storage side. You are still storing the same file. The segments themselves are objects[,] and the manifest file... that itself is an object."* Object storage plus a CDN together provide almost everything needed for a video streaming platform — the real engineering effort is the transcoding pipeline and the background job/queue/worker system triggered on every upload, not the serving mechanism, which major object storage providers and CDNs have already solved. Practical guidance: if video serving is a small feature of your product, use a hosted video service (the presenter has used **Mux** and **Bunny CDN**) and let them handle transcoding; only build the whole pipeline yourself if video streaming is genuinely 90% of your platform, where the cost math demands it.

![Nothing changes on the storage side](images/20_nothing_changes_storage_side.jpg)
*[41:50] The bucket holds `video/9f2c/1080p/seg0001.ts`, `.../1080p/seg0002.ts`, `.../720p/seg0001.ts`, `.../720p/seg0002.ts`, and `video/9f2c/master.m3u8` (the manifest, also an object) — "every segment is an object."*

## 17. Cost: storage, operations and egress [43:18 – 45:14]

Three things you pay for: **storage**, measured per gigabyte per month; **operations**, billed per request, where writes/mutations (PUT, DELETE, etc.) are roughly **10 times more expensive** than reads (GET); and **egress** — *"all the data that is going out of your cloud provider."* Any time a user (or you) fetches a file, that counts as egress. **Cloudflare R2** is called out as a well-known object storage provider offering **free egress** — *"it does not charge you a single [cent]... no matter how much data that you fetch,"* which the presenter notes is a huge deal at scale. Pricing details change every few years, so the presenter directs viewers to check the provider's pricing page rather than treat any specific numbers as durable.

![Egress: every byte crossing the line is billed](images/21_cost_egress_diagram.jpg)
*[44:20] "egress: all the data going out of your cloud provider" — your users ↔ the bucket, with the connecting line marked "billed" — "every byte that crosses that line has a price on it."*

## 18. Recap of both parts [45:14 – 49:37]

The video closes with a recap spanning both Part 1 and Part 2, built up on screen as a 12-box grid:

- **Why it exists** — a local filesystem does not scale.
- **What it gave up** — no editing in place, no rename, no folders.
- **What you get back** — infinite capacity, 11 nines of durability, a plain HTTP interface.
- **What an object is** — a key, some bytes, some metadata.
- **Keys** — generate them yourself, entropy at the front, ownership encoded in.
- **Behind the scenes** — a metadata plane, a data plane, erasure coding.
- **Durability is not backup** — backup = versioning + replication, you turn both on.
- **Never LIST** — the database records what exists, fetch the exact key.
- **Uploads** — stream the small ones, presign the large ones, POST policy, not PUT.
- **The upload lifecycle** — record intent first, verify with HEAD after, clean up the rest.
- **Large files** — create, parts, complete; part size from file size; abort rule from day one.
- **Downloads** — never relay through your own server; CDN + private bucket.

Plus two closing lines: *"ranges: seek, resume, download in parallel"* and *"video: segments, a manifest, and a player that adapts."*

In the narration: *"Object storage exists because our local file system, local file storage does not really scale. And object storage scales by giving up this very important property which is called mutability which means no editing in place, no rename, no folders, no locks[,] and in exchange for effectively infinite capacity and what AWS calls as 11 [nines] of durability and a complete HTTP interface."* An object is *"a key, some bytes and some metadata in a completely flat name space which is your bucket. Folders in object storage are just a group by operation on a string."* Always generate the key yourself: high-entropy strings at the front, ownership information encoded inside, and set metadata at write time, because *"you can't update the med[ata] without rewriting the whole object."* Durability comes from **erasure coding**, described as *"a cheaper and stronger strategy compared to replication."* Durability is **not** backup — *"backup means versioning and replication which you have to explicitly do."* *"Never issue, never run a list request on top of the bucket unless you know what you're doing"* — the database is always the source of truth for what files exist; object storage is for fetching the exact key back, not browsing.

Small files can go through your server as long as they're streamed with a body-size limit; large files should go directly from the browser via pre-signed URLs, and you should *"always use pre-signed post URL with a content length range and never a plain pre-signed put request because a pre-signed put request is a[n] unlimited write capability and someone can abuse that if they want."* Always record client intent in your database before the upload starts; once the client calls the complete API, verify with a HEAD object call, then run a background process to clean up abandoned uploads. For large files: multipart upload — create, parallel parts, complete — with the part size always computed dynamically from the file size, never trusting ETags on multipart objects, and always setting the abort-incomplete-multipart lifecycle rule on every bucket from day one. For downloads: never use your server as a relay or proxy; always use a pre-signed GET, and prefer the CDN + private-bucket pattern, which *"works very well in a lot of cases."* Range requests are how seeking, resuming, and parallel downloads all work, natively supported by object storage. For video, segment it and let specialized players adapt, segment by segment.

![Full two-part recap grid](images/22_recap_full_grid.jpg)
*[49:30] The complete 12-box recap: why it exists / what it gave up / what you get back / what an object is / keys / behind the scenes / durability is not backup / never LIST / uploads / the upload lifecycle / large files / downloads — plus "ranges: seek, resume, download in parallel" and "video: segments, a manifest, and a player that adapts."*

---

## Key takeaways

- A single PUT breaks above ~5 GB (a hard API limit), is all-or-nothing on failure, can't saturate a network link with one TCP stream, and gives poor progress/no pause — hence multipart upload.
- Multipart upload is three calls: Create (returns an upload ID / staging area, object doesn't exist yet), Upload Part (independent, parallelizable, any order, returns an ETag per part), and Complete (a fast metadata-only operation regardless of object size).
- Part size = `max(your default, file size / 10,000)`, because of the hard 10,000-part cap; a 16–32 MB floor is the sweet spot between fewer parts and cheap per-part retries (16–64 MB range).
- The ETag on a multipart object is `MD5(concatenated per-part MD5s)-<part count>`, not the MD5 of the file — use per-part/full-object checksums (CRC32C/SHA-256) or your own client-side SHA-256 in metadata for real integrity checks.
- Incomplete multipart uploads are invisible to LIST/console but still billed forever — always set a lifecycle rule to abort incomplete multipart uploads after 7 days.
- Production architecture: browser inits with the backend → backend creates the multipart upload, pre-signs part URLs, records a `pending` DB row → browser PUTs parts directly to the bucket (4–6 concurrent) → browser calls complete on the backend → backend completes on S3, HEAD-verifies, flips DB status, emits an event.
- Implementation notes: pre-sign part URLs in batches (not all 10,000 up front); 4–6 concurrent PUTs is the sweet spot; `Blob.slice()` keeps memory bounded to part size × concurrency; expose the ETag header in CORS or the browser can't complete the upload. Resumable uploads fall out of this via ListParts.
- Never proxy downloads through your backend — it ties up a worker for the whole download and you pay bandwidth either way; go bucket/CDN-direct instead.
- Two main download patterns: (1) public/CDN-fronted bucket with long cache-control and content-addressed keys for objectively public content; (2) pre-signed GET for private content — but a plain pre-signed GET kills CDN cache hit rate (different URL every time), fixed cheaply by rounding expiry to the top of the hour, or properly by letting the CDN sign its own URLs/cookies at the edge.
- Range requests (HTTP 206 / Content-Range / 416) are native to object storage and unlock seeking (byte-offset jump), resumable downloads, and parallel multi-connection downloads.
- Segmented streaming (HLS/DASH) transcodes a file into quality renditions, chops them into segments, and writes a manifest; the player adapts by measuring its own download speed. Nothing changes on the object storage side — segments and the manifest are just objects; the real engineering is the transcoding pipeline, not serving.
- You're billed for storage (per GB/month), operations (per request; writes ~10x reads), and egress (data leaving the provider) — Cloudflare R2 is notable for free egress.
- Overall series recap: object storage trades mutability for infinite capacity, 11-nines durability, and an HTTP interface; never LIST a bucket to discover what exists — keep that in your database and fetch by exact key.

---

*Method: transcript and chapters via yt-dlp; storyboard sprite sheets for a first pass; video downloaded locally (format 299, 1080p60) and exact frames extracted natively at 1920×1080 with PyAV, refined with windowed scans around each candidate timestamp.*
