# Transcript — 24. Object Storage - Everything You Need to Know: Part - 2

Source: YouTube auto-generated captions (ASR), timestamps in `[m:ss]`. Raw, unpunctuated machine transcription — line breaks follow the caption cue boundaries, not sentences.

**Known ASR substitutions** (kept as-is below; read with these in mind, do not treat as different concepts):
- "menu" → MinIO (the local object-storage instance used in demos)
- "med" / "med a" → metadata
- "bite" / "bites" → byte / bytes
- "resign" / "resend the URL" (in the pre-sign context) → pre-sign
- "abot" → abort
- "canled" → cancelled
- "mgabit" / "mgabyte" → megabit / megabyte
- "dduplication" → deduplication
- "course" (in the CORS context, e.g. "course config", "the course thing") → CORS
- "city itself" (in the CDN context, "the city itself has full control over the caching") → CDN
- "Cydian" → CDN (e.g. "Bunny Cydian" = Bunny CDN)
- "Mox" → Mux (the hosted video service)
- "XXT" → xxd (the hex-dump CLI tool)
- "V row" → DB row
- "wedn" → wedding (file-name example, "wedding/reception.mp4")

---

[0:00] Everything we have done so far works
[0:03] great for a few hundred megabytes. Now
[0:07] let's talk about large files and we will
[0:10] see why a single put request stops
[0:14] working and there can be around four
[0:18] separate reasons for that. Reason one is
[0:22] hard limit which means that a single put
[0:26] request a single upload request cannot
[0:28] exceed more than 5GB and this condition
[0:32] is not enforced by any specification or
[0:35] your back end. It is enforced by the API
[0:39] itself by the object storage itself. So
[0:43] if your product accepts something like a
[0:45] big videos or CAD files or database
[0:49] terms or some kind of big wedding
[0:52] footage, drone footage, anything these
[0:54] files tend to be very large in size.
[0:57] That's why if you are accepting any of
[1:00] these kinds of large files, then you are
[1:04] architecturally required to implement
[1:07] something else instead of what we have
[1:10] seen so far. Reason two is that a single
[1:14] put request is either all or nothing. So
[1:18] if you are uploading a file and you have
[1:21] reached till 4.8 GB of the whole 5GB
[1:26] file and at that moment your Wi-Fi
[1:29] blinks for a while maybe the power
[1:31] changed from your main connection to
[1:34] your backup connection. So during that
[1:37] one moment your Wi-Fi goes off and comes
[1:39] again and the moment that happens your
[1:41] upload is canled. There is no resume
[1:44] button there and the next time you
[1:46] attempt it again starts from zero and on
[1:49] a real consumer connection which means
[1:53] that most people who are on their mobile
[1:56] data not a professional Wi-Fi which has
[1:59] around 100 or 200 Mbps speed on typical
[2:03] mobile networks the transfer would have
[2:06] taken around 20 to 30 minute and in
[2:10] between that transfer even if the
[2:12] network glitch es for once their whole
[2:15] operation is canceled and they have to
[2:17] start again from scratch and the network
[2:20] glitching for a while is very common
[2:22] especially when you are on a mobile
[2:24] network. Reason three is throughput and
[2:28] this one goes into networking a little.
[2:31] It it means that a single TCP connection
[2:34] which is the connection using which we
[2:36] communicate the client and server. TCP
[2:39] is the one that exist behind HTTP.
[2:42] Anyway, a single TCP connection it
[2:44] cannot saturate a network link which
[2:48] means that the throughput is is limited.
[2:51] It is bounded roughly by the window size
[2:55] divided by the roundtrip time and on top
[2:58] of that it is extremely sensitive to any
[3:00] kind of packet loss. If you lose one
[3:02] packet, the whole congestion window
[3:05] collapses and it has to climb back up
[3:08] again. And because of that, you might
[3:11] have a 200 mgabit connection, any of the
[3:15] 500 connection that we have these days,
[3:18] but still your single stream upload it
[3:21] stays at 30 mgabits. And this is the
[3:24] reason why. And the fix for that is at
[3:27] the network level, which is just more
[3:29] number of connections. So multiple
[3:32] parallel streams they each will get
[3:34] their own congestion window and even if
[3:37] one of them starts stalling it it will
[3:39] not affect the others. And this is
[3:41] exactly why if you have used download
[3:43] managers like internet download manager
[3:45] or free download manager these download
[3:48] managers the reason they are able to
[3:51] push the download speed is not because
[3:54] they affect anything physically. They do
[3:56] not really affect your network speed.
[3:58] What they do is they open eight
[4:02] different connections for the same thing
[4:04] and they start downloading in parallel.
[4:07] Then the reason four is user experience.
[4:09] If you have a single put request, the
[4:12] progress that you'll get is is very
[4:14] rough. It is not very precise and on top
[4:18] of that there is no ability to pause.
[4:20] There is no ability to survive an
[4:22] upload. If for some reason uh some kind
[4:25] of network connection error happens or
[4:27] the tab closes or something like that
[4:30] because of all these reasons we have
[4:32] this technique called a multi-art upload
[4:34] and the whole protocol is only three
[4:38] calls. Step one it is create multiart
[4:41] upload. Here what happens you tell the
[4:44] service your object provider service the
[4:47] bucket the key the content type and in
[4:51] return it gives you back an upload ID
[4:53] and what is that upload ID? It is
[4:55] basically a staging area. If you have
[4:58] used git you will know what staging
[5:01] means which is it is not yet committed
[5:04] and you have some dirty changes in the
[5:07] area and if you want you can get rid of
[5:10] them. So a staging area which is the
[5:13] phase before you finally make a commit.
[5:16] You can imagine it like that. So this is
[5:19] the area where all these parts that we
[5:22] are going to see they will accumulate.
[5:24] They will get stored. But at this point
[5:28] nothing exists right? Nothing exists at
[5:30] your key. Which means that if someone
[5:33] does a get call, if someone tries to
[5:35] fetch that particular key, that
[5:37] particular object, they are going to get
[5:39] a 404 not found error because it is
[5:42] still in the staging area. The object
[5:45] has not been created yet until the very
[5:47] end where we will commit. Now step two
[5:50] which is upload part which is once per
[5:53] chunk you send the upload ID a part
[5:56] number and the bytes and the important
[5:59] property here is all of these are
[6:02] completely independent HTTP requests and
[6:06] because of that they can go in parallel
[6:08] and they can go in any order which means
[6:11] part seven if you have seven parts it
[6:13] can arrive before part two arrives there
[6:16] is no constraint there is no limitation
[6:18] about the ordering of the chunks and
[6:21] because of that each one if it fails for
[6:24] some reason it can be retried
[6:26] individually without affecting any other
[6:28] chunks any other requests. Okay. And
[6:31] each successful part once it reaches the
[6:34] service that comes back with a E tag. We
[6:38] have already discussed one property of E
[6:40] tag while we are discussing about
[6:42] conditional rate. Then this is the next
[6:44] property the next use of E tag which is
[6:47] during multipart uploads. So after each
[6:49] successful attempt you will get an E tag
[6:50] back and you have to keep those. Why?
[6:53] Because you will need them at the end.
[6:55] Now let's go to step three which is
[6:57] complete multiart upload where you send
[7:01] the upload ID plus the complete list of
[7:04] the part numbers and their e tags in one
[7:07] order. And once you send that the
[7:10] service it combines all of them into one
[7:14] object. And the the magical the
[7:17] surprising part here is it does not
[7:19] matter how many chunks there are how
[7:22] large the final object is. So even if
[7:25] for a 50GB object this whole call this
[7:29] the final completion call it is still
[7:32] the same time which means it is very
[7:34] fast. It does not depend on the size of
[7:36] the object. It does not depend on the
[7:38] how many chunks that you're trying to
[7:39] combine because the service our object
[7:42] storage provider it is not really
[7:44] physically combining all the 50 GB of
[7:48] data. Why? Which we have already
[7:50] discussed because it is a metadata
[7:52] operation. What it does it records that
[7:56] this object it consists of all these
[7:59] parts in this order. So it it it records
[8:02] the structure of that object instead of
[8:05] actually combining the data in forming
[8:07] one object and that is why it is
[8:09] extremely fast. This is one of the
[8:11] distinction that we made earlier which
[8:12] is the different jobs of the metadata
[8:15] plane and the data plane. Okay. Now
[8:17] let's talk about the last tool which is
[8:20] there is a hard limit. There is a hard
[8:22] cap of 10,000 parts, 10,000 different
[8:27] chunks that you can upload with
[8:28] multipart, which means that the the size
[8:32] of the chunk that you're choosing for
[8:34] each part, the size of each part, it
[8:36] depends a lot on what you're trying to
[8:38] achieve. So, if you just go ahead with a
[8:41] default size, something like 5 mgabytes
[8:43] per part. So, 5 mgabytes*
[8:47] 10,000 is 50 GB, which means that that
[8:49] is the largest file you can upload. You
[8:51] cannot upload beyond that because each
[8:53] file each chunk has already taken five
[8:56] MB decided by you and there is a hard
[8:59] cap of 10,000. So by mistake if you
[9:02] choose 5 MB and you start uploading a 60
[9:06] GB file using multipart upload then your
[9:09] upload will fail exactly at the part
[9:12] 10,000. after 10,000 it allow you
[9:16] exactly at the part 10,01 it'll fail
[9:19] after 50 GB has been transferred which
[9:22] is a very expensive operation that is
[9:25] why the correct approach here is to
[9:28] compute the part size keep the part size
[9:30] dynamic depending on the file size
[9:32] instead of keeping a default size. So
[9:35] take the whole file size and divide it
[9:38] by the 10,000 and whatever number you
[9:41] get that is the number of parts that you
[9:43] need to send to complete this object.
[9:46] But dynamic is something that we should
[9:50] not always do because if it is a small
[9:53] file then it does not make sense for us
[9:54] to make it 10,000. So there should be
[9:58] another dynamic formula somewhere which
[10:01] decides let's say we have a default size
[10:04] of 16 or 32 MB and we have an object
[10:09] which is of a few GBs and we do this
[10:12] whole calculation of divided by 10,000
[10:14] and etc and the final part number that
[10:17] we decide it should be whichever is
[10:19] larger either your default number that
[10:21] you have already decided based on your
[10:24] typical usage of your app or the part
[10:27] number whichever is largest you can take
[10:30] it that gives you a very good balance of
[10:33] uh choosing the part number. I
[10:34] personally use around 16 or 32 mgabyte
[10:40] as a floor which means that it can
[10:42] handle files up to a 160 or 320 GB
[10:48] without thinking a lot about the formula
[10:50] and all. So why not just use huge parts
[10:55] like big parts? The reason is because
[10:57] the part is going to be your retry
[11:00] granularity which means that if a single
[11:03] part fails you have to of course retry
[11:06] the whole part you have to resend the
[11:08] whole thing with a new request. So if
[11:11] you are on a mobile connection and the
[11:13] part size is 500 MB 500 mgabyte and that
[11:17] part that particular part fails then you
[11:20] have to again retry with 500 MB of data
[11:23] as compared to if these are small parts
[11:26] which means that uh if it is around 16
[11:29] to 32 MB then retries become very cheap
[11:32] you don't have to worry a lot about
[11:34] retry being expensive. So 16 to
[11:38] somewhere around 64 as max is the
[11:41] perfect sweet spot which takes care of
[11:44] pretty much everything. Okay. Now let's
[11:46] talk about a famous bug which is related
[11:49] to E tag. For a normal single put
[11:52] request the E tag of that object is
[11:55] going to be MD5 hash of its contents.
[11:58] MD5 is a famous hashing algorithm
[12:01] hashing function which gets used for
[12:03] this. So a lot of people they very
[12:06] reasonably write these integrity checks
[12:09] which say that hash the file locally and
[12:13] after they receive the e tag they
[12:15] compare it and if both the hashes match
[12:19] then the file upload was clean. This
[12:22] works well when you are doing the normal
[12:25] upload but the moment you start using
[12:27] the multiart uploads the e tag that you
[12:30] receive it is not the MD5 hash of the
[12:33] thing that you just uploaded. What in in
[12:36] case of multiart uploads it is the hash
[12:39] the MD5 hash of each binaries MD5 hash
[12:44] and then a hyphen and then the number of
[12:47] parts. So if you check the e tag of a
[12:50] multiart upload you'll see something
[12:52] like -42 in the end. So if you need uh
[12:56] real end to-end integrity, you should
[12:59] not use e tax. There is a separate
[13:01] feature called the check sum feature.
[13:03] The modern SDKs if you're using AWS S3,
[13:06] the modern AWS S3 SDK, they will compute
[13:09] a CRC 32C or a 256 per part and they
[13:15] will let you request a full object check
[13:17] sum and the service will verify it for
[13:20] you. Or what you can do is which I
[13:23] usually do which is compute your own SHA
[13:26] 256 hash of the file on the client send
[13:31] it as user metadata and verify it in a
[13:34] background job after upload. If you do
[13:37] that that will also give you uh
[13:39] dduplication for free. Okay. Now let's
[13:42] talk about the fourth call which is abot
[13:45] multiart upload. Let's look at what
[13:48] happens when a multi-art upload fails
[13:51] halfway. Let's say you have uploaded 300
[13:54] parts and each is around 32 MB. So
[13:58] that's roughly 10 GB of data sitting in
[14:01] the staging area. Then the user closes
[14:04] the tab and completion the complete
[14:07] multiart API that has never called and a
[14:10] bot was never called. What happens then?
[14:13] those 10 GB of data they are still
[14:16] stored and you will be still build for
[14:20] them every month forever even though you
[14:22] cannot see them why because they don't
[14:25] really show up when you do the bucket
[14:27] listing when you call the list API in
[14:29] the bucket why because the object itself
[14:32] the list tries to find the objects and
[14:34] since these are multipart uploads the
[14:36] object does not exist yet so this is a
[14:40] bucket I set up for this video and And
[14:43] if you look at the console, it shows one
[14:45] object in it. A 184 mgabytes object. So
[14:51] as per us, as per what we see in the
[14:55] console, this is the object. This is the
[14:57] size of the data that we are being built
[14:59] for right by AWS. Now if we ask the API
[15:04] using our AWS CLI, what do we ask? The
[15:07] command is to list all the multiart
[15:10] uploads that are started but never
[15:14] finished. That's what this command does.
[15:16] And as you can see, there are three of
[15:18] them which are initiated days ago. And
[15:21] some of the parts that were already
[15:23] pushed, they are still sitting there
[15:25] totaling around 460 MB. And none of
[15:30] these appear anywhere in any kind of
[15:33] listing API. and they also don't appear
[15:36] in the console as we just saw but you
[15:38] are still paying for it. So what is the
[15:41] solution for this? It is to add a life
[15:44] cycle rule which says abort or cancel
[15:48] any incomplete multiart uploads after 7
[15:51] days instead of accumulating all those
[15:54] for days and weeks and months. And that
[15:58] is a configuration you should have for
[16:01] every single bucket that you configure
[16:03] in your production before you start uh
[16:06] writing any feature before you start
[16:08] writing any code. 7 days is a very good
[16:11] balance a very good default. It it does
[16:14] not really cost you anything and it
[16:16] permanently uh closes a leak. So very
[16:19] important thing to keep in mind once you
[16:21] start uh using multipart uploads. Now
[16:25] that we have learned about both and
[16:27] multipart, now it's time to combine them
[16:30] because that is what we use in
[16:32] production for uploading large files
[16:35] from web from our browsers. So this is
[16:38] what the full architecture would look
[16:39] like. First, your browser makes an API
[16:43] call to your back end which is something
[16:46] like post/uploads/init
[16:50] and it sends the file name, the size of
[16:53] the file and the type of the file. Then
[16:55] what your back end does, it uh checks
[16:57] whatever authentication and
[16:58] authorization it has to do. It will
[17:01] compute what is the ideal part size that
[17:03] we just talked about which is either the
[17:06] default or the dynamic part size
[17:09] whichever is the largest. Then it will
[17:11] call create multiart upload and it will
[17:15] insert a row in our database with a
[17:18] status called as pending which we
[17:20] already talked about in the first video
[17:22] and then it will presend the URL for
[17:23] each part and as a response to the
[17:27] browser it sends the upload ID the part
[17:29] size for each part and all the URLs for
[17:32] each part. Then it's time for the
[17:36] browser to communicate with the bucket.
[17:38] So the browser starts n parallel
[17:42] requests whatever the ideal concurrent
[17:45] connection uploads that you think is the
[17:47] right around four to six maybe. So n
[17:51] means four to six parallel put requests
[17:54] from the browser to the bucket. After
[17:57] those are done, then the browser calls
[18:00] an API to our back end again, something
[18:03] like post/upload/complete.
[18:06] And here it attaches the upload ID and
[18:10] an array of all the parts. For each
[18:12] part, it will send the part number and
[18:15] the E tag for that. on the back end side
[18:18] our API it will then try to connect to
[18:21] our bucket our S3 and it will call the
[18:24] complete multiart upload request after
[18:27] that is done as you have discussed in
[18:29] the first video it will do a head call
[18:31] head object call for a verification
[18:34] whether the content type the size and
[18:36] the number all of them match or not for
[18:38] the object that was claimed by the
[18:41] browser after that is done it will turn
[18:44] the particular DB V row from status
[18:48] pending to status completed or status
[18:50] ready whatever and on top of that if you
[18:53] have a Q- based architecture for
[18:55] different needs the back end will emit
[18:58] an event something like file.uploaded
[19:00] uploaded event into the queue so that
[19:03] the queue can if it wants it it can do
[19:05] some kind of audit logging or it will
[19:07] send the event back through websocket to
[19:10] front end to show so some kind of UI
[19:13] confirmation. That's pretty much the
[19:15] whole architecture of multiart upload
[19:19] combined with pre-signed URLs. A few
[19:21] notes on this whole architecture is do
[19:24] not pre-sign 10,000 URLs up front if
[19:28] that is the number of parts you require
[19:31] or the browser requires for the size of
[19:33] the file. Instead, what you can do, you
[19:35] can pre-sign in batches of maybe a 100
[19:40] as the browser works through them as it
[19:43] finishes the uploads. Otherwise your
[19:46] response for the init API call by the
[19:49] browser it will become a few megabytes
[19:51] of JSON. Second note the concurrency
[19:54] that we talked about for the parallel
[19:56] put requests from the browser to the
[19:58] bucket four to six parallel requests put
[20:02] requests are the good balance a perfect
[20:05] sweet spot. If you try to push beyond
[20:08] that then you might encounter issues uh
[20:11] where you are fighting for the same
[20:14] bandwidth between different devices of
[20:16] the network or different processes.
[20:18] Third, the browser can read a slice of a
[20:22] file without loading the whole thing.
[20:25] Why? Because if you have worked with any
[20:27] of the front-end libraries, a file
[20:29] object, that's how we in JavaScript
[20:32] interact with files in browsers. It
[20:35] gives you a slice method. If you call
[20:38] that, it returns you a blob. And that
[20:40] blob that we call it is lazy. Which
[20:43] means it is not loaded up front. It is
[20:47] only loaded into memory when it is
[20:49] required. So the memory usage is related
[20:53] to the part size not the complete object
[20:55] size. So it will be around the part size
[20:59] times the concurrency not the complete
[21:02] file size. Fourth and this is about the
[21:05] course thing that I mentioned at the end
[21:08] of the last video. You have to expose
[21:11] the E tag response header in the buckets
[21:14] in your S3 buckets course config
[21:17] otherwise your browser your JavaScript
[21:20] cannot read the E tag of the response
[21:23] that the bucket sends back and you
[21:26] cannot complete the upload. And after we
[21:28] do all of these the capability to resume
[21:32] a big upload we get that automatically.
[21:36] So if the page is refreshed the client
[21:39] our browser it asks our API this
[21:42] question which is but do I have an
[21:45] upload in progress for this particular
[21:46] file and then our back end looks up in
[21:49] our database and finds that pending row
[21:52] and it calls the list parts function
[21:55] call again with the upload ID to find
[21:58] out exactly which parts the bucket
[22:01] already has in the staging area. And
[22:04] then it returns a fresh set of
[22:07] pre-signed URLs only for the missing
[22:09] ones, the ones that got cancelled or
[22:11] that got failed because of the browser
[22:14] refreshing or the browser tab closing.
[22:16] So the client takes those parts and it
[22:19] resumes from that point instead of
[22:22] starting from zero. So somewhere from
[22:25] part 341 or something like that. Okay.
[22:28] So this is the same upload page but the
[22:32] file this time that we are trying to
[22:34] upload is of 2GB. So let's look at what
[22:37] the server does with it. Unlike before,
[22:40] it does not sign one URL. It starts a
[22:43] multi-art upload and the plan the whole
[22:47] strategy it comes back with is the part
[22:50] size is going to be uh 16 MB each and
[22:54] the total number of parts are going to
[22:56] be a 125 and at a time decided by the
[23:02] browser at a time five of them are going
[23:06] to go to the bucket. So the concurrency
[23:09] limit that we talked about for
[23:11] parallelly uploading the parts from the
[23:14] browser to the bucket in this case it is
[23:16] five here. So as you can see from this
[23:19] grid every square in this grid is one
[23:21] part. Total we have around uh 125 parts.
[23:26] The gray means those parts are waiting
[23:29] to be uploaded. The blue ones that you
[23:32] see blinking those are inflight requests
[23:34] which means they are currently being
[23:35] uploaded and at a time you can see that
[23:38] five of them are blinking in blue which
[23:40] means five of them are being uploaded in
[23:42] parallel. The green means those are
[23:44] already uploaded. So this whole process
[23:47] of the grid filling in with the inflight
[23:49] request with the completed with the
[23:51] waiting all of these can be combined
[23:54] together to form a formula to show this
[23:57] progress bar in which instead of
[23:59] glitching it shows a continuous
[24:02] progress. And if you see the network
[24:04] panel you'll see around 125 separate put
[24:08] requests for each part. And all of them
[24:11] are going straight into the bucket's own
[24:13] domain. They are not going to our back
[24:15] end. And the rate and the estimate which
[24:19] we are showing here for the progress
[24:22] they are computed. They are not given to
[24:25] us by the server. They are computed from
[24:27] the parts that are already finished and
[24:30] the parts that are waiting to get
[24:32] uploaded. And because of that those
[24:34] since those are stable numbers that is
[24:36] why they the progress part does not jump
[24:38] around. And finally when the last part
[24:41] lands once the last part is finished the
[24:44] browser sends one more request which is
[24:46] the complete request to our API not to
[24:50] S3 to our API with the list of parts and
[24:53] their e tags. Okay now that the file is
[24:56] in the bucket and a user wants it back.
[24:59] So far we have been talking about
[25:02] uploads different kinds of upload
[25:03] different patterns of upload multipar
[25:05] resuming cancelling all this stuff. Now
[25:08] it's time to talk about downloads
[25:10] because downloads are the cases where
[25:13] people spend most of their data. The
[25:16] number of times browsers or apps fetch
[25:19] files is far greater than the number of
[25:22] times they upload. Right? So now let's
[25:25] understand the download side of our
[25:28] buckets. The first rule and this is
[25:30] something we talked about uploads also
[25:33] but it again repeats here but this time
[25:36] it is more important which is do not
[25:38] relay or do not proxy your downloads
[25:41] through your application through your
[25:42] back end. Why? Because if your handler,
[25:45] you have your handler, it does a get
[25:48] object call to our object storage and
[25:53] then it copies the bytes whatever it
[25:55] gets to the response one by one. Then as
[25:59] we uh discussed earlier every download
[26:03] it involves it consumes it keeps busy
[26:06] one of your servers workers either your
[26:09] go routine either your event loop or
[26:11] something like that for the entire
[26:14] download duration and typically in our
[26:17] production we pay for bandwidth we don't
[26:21] just pay for our CPU cycles or memory we
[26:26] also pay for how much data is being
[26:28] traveled felt through your network. If
[26:30] your infrastructure is somewhere like
[26:33] AWS or pretty much every single
[26:35] infrastructure whatever that you're
[26:36] using platform as a service or any cloud
[26:38] provider they charge for bandwidth. On
[26:41] top of all these disadvantages the
[26:43] downloads itself are slow. Why? because
[26:47] compared to the the right solution which
[26:49] is CDN with caching that we'll talk
[26:52] about soon which has zero bandwidth cost
[26:55] because the data does not travel through
[26:58] your server but it also offers very fast
[27:02] downloads why because CDN servers are
[27:04] usually spread across the whole world in
[27:06] every region in every country as
[27:09] compared to a server which is maybe in a
[27:12] particular region or two three different
[27:14] regions. So ideally whatever data is
[27:19] going out of your bucket whenever users
[27:22] request the file they should go directly
[27:25] from the bucket or the CDN if you have
[27:28] configured that for latency reasons then
[27:32] directly from CDN. It should never go
[27:34] from your server as a relay. So for this
[27:36] we have around three different patterns.
[27:39] The number one pattern it is pretty
[27:42] simple. If the content that is being
[27:44] requested it is like objectively public
[27:48] things like your websites, your apps
[27:51] images, your CSS bundle or the product
[27:55] images which are supposed to be public,
[27:58] which are accessible to anyone and you
[28:00] don't care about the security or
[28:02] privacy, then make the bucket public or
[28:06] even better put a CDN in front of it and
[28:10] make the bucket private. put a CDN in
[28:13] front of it and only let the CDN read
[28:15] the bucket and on top of that you can
[28:17] set a very long cache control and use a
[28:21] content addressed key which means that
[28:24] the the key is the hash of your contents
[28:27] whatever file it is that's what we mean
[28:29] by content address and it is a very
[28:31] popular term whenever we are talking
[28:33] about CDNs so make the keys content
[28:36] addressed and if you do that your whole
[28:39] URL for those objects will change
[28:42] whenever the content changes and you
[28:44] don't have to worry about anything. Very
[28:46] straightforward pattern and it is used
[28:48] very widely. This is going to be the
[28:51] cheapest and the fastest option that is
[28:54] available to you. Then comes pattern two
[28:58] which is pre-signed get which is pretty
[29:00] much similar to what we saw with
[29:03] pre-signed put where presigned put but
[29:07] here instead of pre-signing a put
[29:09] request you will resign a get request.
[29:12] So the whole workflow of browser being
[29:16] able to communicate with S3 it is going
[29:19] to be the same for presign get also your
[29:22] browser will send a request to your
[29:25] server. Your server your back end will
[29:28] authorize the request by checking
[29:30] whether the user has access to this
[29:33] particular object that they are
[29:34] requesting or not. And if they are
[29:37] allowed to access this, you will give
[29:40] them back as a response a URL a
[29:43] pre-signed get that is only valid for
[29:45] around let's say 5 to 15 minutes
[29:48] whatever works for your app. Now there
[29:51] is a problem here with pre-signed get
[29:54] that we need to pay attention to which
[29:56] is a pre-signed URL. It contains a
[30:00] timestamp and a signature. So every time
[30:04] a user requests the same file they get a
[30:08] different URL which means that from a
[30:11] CDN's point of view the content delivery
[30:14] network every request that you are
[30:16] making from a CPOV it is a different
[30:20] resource it is for a different object
[30:22] and because of that your cache hit rate
[30:25] the number of times you are able to get
[30:28] that data back from the cache is going
[30:30] to be zero. So now you have put a CDN in
[30:33] front of your bucket exclusively for
[30:36] caching but it is not able to cache. It
[30:38] is not really doing anything and you are
[30:41] still paying for the full bandwidth the
[30:44] egress. Egress is the term that we use
[30:47] in infrastructures whenever we are
[30:48] talking about data going out. So for
[30:52] this issue there are two different
[30:53] fixes. The cheap one is to change the
[30:57] expiry. So instead of signing with
[31:00] something like this is valid for next 15
[31:02] minutes from now, you will sign like
[31:05] this. This is valid until the top or the
[31:09] next hour. So every user who requests
[31:13] that file within the same hour, it will
[31:16] get the same URL and the CDN is able to
[31:19] cache it. But you will lose a bit of a
[31:22] precision on the expiry time by gaining
[31:25] a little cash it ratio. But if you want
[31:28] to do the proper fix the right way
[31:30] because uh you have already reached your
[31:33] scale then you can use uh you should use
[31:36] the CDN itself has its own signed URLs
[31:40] or signed cookies. So the authorization
[31:43] thing that happens which your back end
[31:45] is doing that happens at the edge. Edge
[31:48] basically means that um the the compute
[31:52] the the small servers that are spread
[31:54] across the whole world that sit at every
[31:58] network node. So the whole authorization
[32:01] process happens at the edge of the
[32:03] network and the city itself has full
[32:07] control over the caching instead of the
[32:10] back end being involved. these uh signed
[32:13] cookies that I mentioned, these are very
[32:16] convenient especially for video because
[32:20] they're a single session of video. It
[32:23] pulls hundreds and thousands of segments
[32:24] of files because the video is being
[32:26] streamed and because of that if it goes
[32:29] through your server your back end you
[32:32] would have had to sign hundreds and
[32:35] thousands of URLs while the video was
[32:37] being streamed. So in this case letting
[32:40] the CDN handle that workload is much
[32:42] more convenient and the right way to do
[32:44] it. Okay. Now let's come to an important
[32:47] part of downloading or fetching which is
[32:49] range requests. It's very important
[32:51] especially with some of the development
[32:54] in our modern web. The idea is very
[32:57] simple here. The idea is very simple
[32:59] here. It lets the client the browser say
[33:02] that don't send me the whole thing. send
[33:05] me the bytes starting from 1 million up
[33:07] to 3 million or 2 million. And the
[33:11] server it responds with status 206 which
[33:15] means partial content as per the HTTP
[33:18] semantics and it also sends a content
[33:23] range header which says which bytes
[33:26] exactly these are and how big the whole
[33:29] thing is going to be. But if the range
[33:32] that the client send, the browser send
[33:35] is invalid or is nonsensical, you'll get
[33:38] the status 416 which is range not
[33:42] satisfiable. This whole thing that I
[33:44] just talked about the client sending the
[33:47] range request, the server communicating
[33:49] the support back with HTTP headers. This
[33:53] is a HTTP semantic. This is not invented
[33:56] by object storage itself. And since in
[33:59] the and if you remember in the first
[34:01] video we talked about where we said that
[34:04] one of the reasons object storage is so
[34:07] convenient, it is so powerful is because
[34:10] everything happens through HTTP requests
[34:13] and HTTP is one of the most common
[34:16] protocols which is implemented by pretty
[34:19] much every single computing device that
[34:21] you can imagine. And now because of this
[34:25] whole uh range read thing which is
[34:27] supported by HTTP, it is also supported
[34:30] by native object storage itself for
[34:34] sending partial objects or ranged
[34:38] objects. And now if you combine those
[34:40] two ideas, HTTP providing the capability
[34:44] for clients to fetch parts of a resource
[34:49] and S3 our object storage supporting the
[34:52] same protocol to send parts of an
[34:55] object. If you combine those, there are
[34:58] a lot of ideas that gets unlocked from
[35:01] that powerful combination. For example,
[35:04] you have a video and you take the
[35:07] scrubber on a video and you drag it to
[35:09] the 30 minute mark. It was on zero and
[35:12] you drag it to 30 minute. The moment you
[35:14] do that, the browser does not have to
[35:17] download the first 30 minutes. What it
[35:20] does? It looks at the files index, the
[35:22] whole files index and it calculates
[35:26] roughly which bite offset is
[35:29] corresponding to the 30 minutes mark.
[35:32] And once it figures that out which is
[35:34] like a like microcond call or
[35:36] milliseconds call it starts a range
[35:39] request starting from that bite and it
[35:42] ignores the first part the first 30
[35:44] minute part and then the request reaches
[35:48] CDN and CDN sends the bite starting from
[35:50] there and it instantly starts playing
[35:54] from that point instead of having to
[35:57] worry about the part that got skipped.
[36:00] Using the same mechanism is how
[36:02] resumable downloads work. For example,
[36:05] as we talked about download managers.
[36:07] Let's say your download manager they got
[36:10] to the bite 400 million and at that
[36:14] point the connection dropped the Wi-Fi
[36:16] stopped working or something happened.
[36:18] The moment it comes back up, the
[36:20] connection comes back up and they have
[36:22] internally some kind of retry mechanism.
[36:25] Then what they do? they re-request from
[36:28] bite 400 million the exact point where
[36:32] it stopped because of the network error
[36:35] and they do that with a range header
[36:38] which we already mentioned. So now when
[36:40] we come back to the idea of parallel
[36:42] downloads that I mentioned which
[36:45] download managers do to boost the
[36:48] download speed without affecting the
[36:50] physical connection itself. This idea
[36:52] sits on top of that and complements that
[36:55] which is open six different connections
[36:58] for the same object and in each
[37:00] connection you handle different ranges.
[37:04] Okay, let's see a demo for this one the
[37:08] range requests here in the terminal if
[37:10] you see the command what I'm asking is I
[37:14] am asking for the first 100 bytes of the
[37:17] object. Now this is communicating with
[37:19] my local instance which is a docker
[37:22] hosted menu object storage instance but
[37:25] that is not the thing to focus here. The
[37:27] thing to focus here is the interaction
[37:30] between the client and the object
[37:31] storage. So if you look at the status
[37:34] the status is 206 which as I said means
[37:38] partial content. Now to also look at
[37:41] something more useful. If we ask for the
[37:44] first eight bytes and we pipe whatever
[37:47] the response that we get to a hex dump
[37:50] using a tool called XXT, what we get is
[37:54] a PNG header. And now because of the
[37:57] whole interaction, because of the range
[37:58] requests and us being able to read a
[38:03] part of the file, we know that this file
[38:06] is a PNG file without downloading the
[38:08] whole PNG, without downloading the whole
[38:10] image. Now here it looks very basic but
[38:13] when we are trying to optimize the
[38:16] performance of our clients and servers
[38:18] having tricks like that in our arsenal
[38:21] is going to help us a lot by minimizing
[38:24] the latency and also reducing waste any
[38:28] kind of bandwidth or processing. And
[38:30] lastly we can also start downloading a
[38:32] large file and if you want we can kill
[38:35] it in between and then we can start
[38:38] resuming it again. The curl command if
[38:40] you see it asks for the range that is
[38:43] missing and depending on that the object
[38:47] store in this case the menu instance it
[38:50] serves it only those ranges and the
[38:53] download keeps continuing instead of
[38:55] starting from scratch. These progressive
[38:58] download over ranges they work very good
[39:02] up to a particular point. But there is
[39:05] one limitation here which we cannot
[39:08] really fix and that is there is exactly
[39:11] one version of the file. And what that
[39:14] means is especially if you look at how
[39:18] different kinds of video rendering
[39:20] architectures work all these streaming
[39:22] sites like Netflix, YouTube, Amazon
[39:26] video, Hot Star, whatever streaming
[39:29] sites, video streaming sites that you
[39:31] notice, they of course have a very
[39:34] complex architecture. But the core idea
[39:36] behind all of them is you don't serve
[39:40] the same file to every user. So all
[39:44] these different companies, all these
[39:46] different platforms, they have this
[39:48] architecture where they are able to
[39:50] detect how good the user's connection is
[39:54] and based on that they either serve a
[39:57] small lowquality file or they serve a 4K
[40:01] very high quality file and that whole
[40:05] thing happens with a technique called as
[40:07] segmented streaming using formats like
[40:11] HLS or DASH.
[40:13] So there what you do you transcode.
[40:16] Transcode basically means converting the
[40:19] internal formats of the video for our
[40:22] own purpose for different different use
[40:24] cases. So you transcode the whole
[40:27] original file into different kinds of
[40:31] qualities. After that you chop you cut
[40:34] down each one into different segments of
[40:38] a few few seconds and in the end you
[40:41] write a manifest file which records
[40:44] whatever that you did and all the
[40:47] mappings for those files basically the
[40:49] listing. Now in the client side when the
[40:52] player the video player whatever that
[40:54] you're using it fetches the manifest
[40:57] first and then it starts fetching the
[40:59] segments one at a time and between these
[41:03] segments between fetching these segments
[41:05] it measures its own download speed how
[41:08] long it is taking to get all these
[41:10] segments and depending on that it
[41:13] decides whether to fetch a higher
[41:16] quality segment or to drop down to a
[41:20] quality depending on how long the last
[41:22] segment took to fetch. That's what we
[41:24] call as adaptive bit rate. You might
[41:27] have heard this phrase a lot when we are
[41:30] talking about videos and audios and
[41:32] streaming and all this stuff. But the
[41:34] the interesting part, the useful part
[41:37] here is nothing really changes from your
[41:40] object storage side. You are still
[41:42] storing the same file. The segments
[41:45] themselves are objects and the manifest
[41:49] file that we just talked about which
[41:51] lists all those segments and maps them
[41:53] that itself is an object. So the object
[41:56] storage plus a CDN if you combine both
[42:00] of them you have pretty much everything
[42:01] you need for building your own video
[42:04] streaming platform. But of course the
[42:07] the hard engineering part here is the
[42:10] whole transcoding pipeline and the
[42:14] background job that gets triggered every
[42:17] time someone does an upload to start
[42:19] this whole transcoding pipeline. The
[42:21] whole cues and workers and all of these
[42:24] things. So that is where the core
[42:26] engineering lies not the serving part.
[42:29] The serving part is already solved by
[42:32] major object storage providers and CDNs.
[42:34] So if this video streaming this video
[42:38] serving is is a just a small feature of
[42:41] your product then you should go for a
[42:44] hosted video service something like Mox
[42:47] or Bunny Cydian those two are the ones I
[42:50] have used and you let them do all the
[42:53] transcoding or whatever that we
[42:55] discussed the the hard engineering parts
[42:58] but if you are building a streaming
[43:00] platform yourself the video streaming is
[43:03] the 90% of the platform then you have to
[43:06] build the whole pipeline yourself to
[43:09] make the cost make sense. Now let's talk
[43:12] about money because the pricing model of
[43:15] what you're using which service that
[43:16] you're using it affects your
[43:18] architecture a lot. So all in all there
[43:21] are three different things that you are
[43:24] built for that you pay for. First is the
[43:26] storage which is measured as per
[43:29] gigabyte per month. That is the number
[43:32] one. Then comes operations which is per
[43:35] request. How many requests that you are
[43:37] making to the object storage. And in
[43:40] requests also the writes the the put
[43:44] requests or any kind of mutations that
[43:46] you are doing deletes or whatever they
[43:50] are roughly 10 times more expensive as
[43:53] compared to reads which is just getting
[43:56] the object doing a get call to fetch the
[43:57] object. And the last one is egress.
[44:01] Egress is the term you'll hear a lot in
[44:03] cloud architecture. Egress basically
[44:05] means all the data that is going out of
[44:09] your cloud provider. So whenever users
[44:13] or you request files from the object
[44:16] storage that is going to be counted
[44:20] under egress because the file went out
[44:23] of the object storage of the cloud
[44:25] provider and that is one of the reasons
[44:28] services like Cloudflare Cloudflare R2
[44:32] which is another very famous object
[44:35] storage provider. It is very famous
[44:37] because it provides free egress which
[44:40] means it does not charge you a single
[44:43] rupee or a single scent. Does not matter
[44:46] how much data that you fetch from your
[44:49] object storage which is a huge deal if
[44:51] if your app requires that kind of volume
[44:55] and the whole cost thing keeps changing
[44:58] every few years. So that is not
[45:00] something I want to cover in a
[45:02] architecture video. So you should refer
[45:04] to the pricing page and all the stuff.
[45:07] Okay, I think that's pretty much all I
[45:09] wanted to cover about object storage. So
[45:12] let's do a recap since it's been a
[45:15] pretty large video in two parts. Object
[45:17] storage exists because our local file
[45:20] system, local file storage does not
[45:23] really scale. And object storage scales
[45:26] by giving up this very important
[45:29] property which is called mutability
[45:31] which means no editing in place, no
[45:34] rename, no folders, no locks and in
[45:37] exchange for effectively infinite
[45:40] capacity and what AWS calls as 11 9 of
[45:45] durability and a complete HTTP
[45:48] interface. All of these are provided in
[45:51] exchange. Then an object is a key, some
[45:54] bytes
[45:56] and some metadata in a completely flat
[45:59] name space which is your bucket. Folders
[46:02] in object storage are just a group by
[46:05] operation on a string. Always generate
[46:08] the key yourself. Put high entropy
[46:12] strings in the front. try to encode, try
[46:16] to store ownership information inside
[46:18] them and set your metadata during write
[46:22] time because you can't update the med
[46:24] without rewriting the whole object.
[46:27] Behind the scenes there is a metadata
[46:30] plane and a data plane. Durability comes
[46:33] from this famous technique called as
[46:37] erasure coding which is used by these
[46:40] object storage providers which is a
[46:43] cheaper and stronger strategy compared
[46:46] to replication. Next durability does not
[46:50] mean backup. Backup means versioning and
[46:54] replication which you have to explicitly
[46:57] do which is not provided to you by
[46:59] default. Never issue, never run a list
[47:03] request on top of the bucket unless you
[47:06] know what you're doing. So if you are
[47:08] doing list request just to see how many
[47:11] files or what are the files your user
[47:13] contains then that is wrong. Always keep
[47:17] your database for that kind of
[47:18] information. Your database should record
[47:22] what are the files available, what file
[47:24] this user has. In object storage, you
[47:27] fetch that exact file back. You don't
[47:29] look what are the things that are
[47:31] available for uploads. Small files can
[47:35] go through your server as long as you
[47:36] stream them and you have a limit on the
[47:39] body size. Large files should go
[47:42] directly from the browser with something
[47:44] called as pre-signed URLs. And always
[47:47] use pre-signed post URL with a content
[47:50] length range and never a plain
[47:54] pre-signed put request because a
[47:56] pre-signed put request is a unlimited
[47:59] write capability and someone can abuse
[48:03] that if they want. Always record the
[48:06] intent of the client of your browser in
[48:08] your database before the upload starts.
[48:11] And once the upload finishes and your
[48:13] client calls the complete API, you
[48:16] verify the whole thing with a head
[48:18] object call and then you run some kind
[48:20] of background process to clean up
[48:23] whatever things that are abandoned. For
[48:25] large files, multiart upload where you
[48:29] start create the parallel parts and you
[48:31] complete and you do the whole browser
[48:34] server and S3 operation. Always compute
[48:38] your part size from the file size
[48:41] dynamically instead of always using the
[48:44] default. Don't trust the E tags on
[48:47] multiart objects and always use the abot
[48:51] incomplete multiart life cycle rule on
[48:54] every bucket that you ever create from
[48:57] day one. For downloads, never use your
[49:00] server as a relay or a proxy. Always use
[49:04] a pre-signed get URL and try to use CDN
[49:07] with a cache with a private bucket
[49:09] pattern which works very well in a lot
[49:13] of cases. Range requests are how we do
[49:16] different kinds of seeking operation. We
[49:18] can do resuming and parallel download
[49:20] and all this stuff and object storage
[49:23] natively supports that. For videos, we
[49:27] try to segment it and we have
[49:29] specialized players to adapt based on
[49:32] the segments. That's pretty much the
[49:35] whole recap.