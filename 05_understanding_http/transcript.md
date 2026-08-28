# Transcript — 5. Understanding HTTP for backend engineers, where it all starts

Source: YouTube auto-generated captions (json3), timestamps in `[m:ss]` format, one caption line per row (lines wrap mid-sentence as YouTube emits them — punctuation/casing is ASR-best-effort, not verbatim grammar).

Channel: Sriniously · Duration: 78:13 · Uploaded: 2024-09-27

## Known ASR (speech-to-text) mis-transcriptions in this file

The auto-captions consistently mis-hear a handful of technical terms. Left uncorrected in the raw lines below; use this key when reading:

- "tessness" / "statelessness" garble → **statelessness**
- "sgtp" / "sttp" / "sdtp" → **HTTP** (recurring throughout)
- "course" / "course flow" / "course error" / "course sets" → **CORS**
- "important" / "it poent" / "EMP poent" / "impotent" → **idempotent**
- "eag" / "dag" (occasionally) → **ETag**
- "Edge pack" → **HPACK** (HTTP/2 header compression)
- "quick protocol" → **QUIC** (HTTP/3 transport)
- "bar token" → **bearer token**
- "med type" → **media type**
- "Contin" (100 Contin) → **100 Continue**
- "cotes" → **codes** (as in "response codes")
- "enginex" / "ninx" → **Nginx**
- "PCP protocol" (final minute) → almost certainly **TCP protocol**
- "burp suit" → **Burp Suite** (the HTTP intercepting proxy tool used in demos)

Quotes used in NOTES.md are verbatim from the lines below (including the garbles above are paraphrased around, per the notes' quoting convention).

---

[0:00] backend is huge and if we start
[0:02] discussing every single component that
[0:04] could be part of it we will be stuck
[0:05] here for years so what we will do is we
[0:08] will only discuss those topics which are
[0:10] used in majority of the code bases let's
[0:13] say 90% of them with that in mind let's
[0:15] talk about HTTP protocol the medium
[0:18] through which our browsers talk to our
[0:20] servers either to send data or to
[0:22] receive data from it and as I said there
[0:24] are a lot of other ways and protocols
[0:27] which clients and servers use to
[0:29] communicate with each other and HTTP
[0:32] being one of the most used ones we will
[0:34] focus on that now there are two ideas
[0:36] which are at the heart of HTTP protocol
[0:39] the first one being tessness what does
[0:42] it mean tessness basically means it has
[0:46] no memory of past interactions so each
[0:49] HTTP request carries all the necessary
[0:52] information for the server to process it
[0:54] such as headers or URLs and methods
[0:57] which we will see in a bit and after the
[0:58] server responds it forgets about the
[1:00] request if a client makes another
[1:02] request the server treats it as a new
[1:05] and unrelated event and it also means
[1:08] self-contained requests since the server
[1:10] does not remember pass requests each
[1:12] request must include all the necessary
[1:15] data such as authentication tokens or
[1:17] session information to handle that
[1:20] specific interaction for example in the
[1:22] case of accessing a user profile the
[1:24] client has to provide credentials like
[1:27] cookies or tokens on every request for
[1:29] for the server to know which user is
[1:31] requesting the data so what are the
[1:34] benefits of that what are the benefits
[1:36] of this stateless model the obvious one
[1:38] being Simplicity stateless design
[1:41] simplifies server architecture because
[1:43] the server does not need to store
[1:45] session information which would
[1:46] otherwise require additional resources
[1:48] and complexity and it also means
[1:51] scalability stateless protocol makes it
[1:54] easy to distribute request across
[1:56] multiple servers because no single
[1:59] server need needs to keep track of a
[2:01] session and if the server crashes it
[2:03] does not affect the state of a client
[2:05] interaction as there is no session or
[2:08] memory of a request that needs to be
[2:09] restored and having said that because
[2:13] HTTP is stateless developers often
[2:15] Implement State management techniques
[2:17] like cookies or sessions or tokens to
[2:20] maintain continuity in interactions
[2:23] where needed like user logins or
[2:26] shopping cards and we'll explore those
[2:28] soon in this series and the second idea
[2:31] is client server model in a typical HTTP
[2:34] request flow there is a client and there
[2:36] is a server always the client typically
[2:39] is a web browser or an application which
[2:42] initiates the communication by sending a
[2:44] request to the server the client is
[2:46] responsible for for providing all
[2:49] information needed by the server such as
[2:51] the URL of the resource or the headers
[2:54] and
[2:55] everything and then there is a server
[2:59] which hosts resources like websites or
[3:01] apis or other content and waits for
[3:04] incoming requests from the clients when
[3:07] the server receives a request it
[3:08] processes it and sends back the
[3:11] appropriate response such as a web page
[3:13] or data or error message or a Json file
[3:17] or a text file or any other kind of
[3:19] content now the thing to remember here
[3:21] is HTTP protocol states that
[3:24] communication is always initiated by the
[3:27] client to get some kind of resp response
[3:30] by the server and throughout our
[3:32] discussion we can go ahead and safely
[3:35] assume that HTTP and https are
[3:38] interchangeable because https to
[3:41] oversimplify it just a more secure
[3:44] version of HTTP but the underlying
[3:46] principles are the same with more
[3:48] security features like encryption and
[3:51] security certificates or TLS stuff like
[3:54] that which boarders too much into the
[3:56] network engineering domain also to send
[3:59] some kind of request or receive some
[4:01] kind of response first the client and
[4:04] the server need to establish some kind
[4:07] of connection mechanism right otherwise
[4:10] how are they going to communicate what
[4:11] is the medium of the communication and
[4:13] for that sgtp uses TCP
[4:17] TCP which is a protocol which is a
[4:20] transmission protocol essentially HTTP
[4:22] does not require the underlying
[4:24] transport protocol to be connection
[4:26] based it only requires it to be reliable
[4:28] and not lose message messages at minimum
[4:31] presenting an error in such cases and
[4:33] among the two most common transport
[4:34] protocols on the internet which are TCP
[4:37] and UDP TCP is considered to be more
[4:40] reliable HTTP therefore relies on the
[4:42] TCP standard which is connection based
[4:45] now this is called an OSI model which is
[4:48] often referred when we are talking about
[4:50] sending and receiving data over a
[4:52] network right and we as backend
[4:55] Engineers often deal with this layer the
[4:58] top layer the layer 7even application
[5:01] layer and so a lot of discussions for
[5:05] example the recent one which we talked
[5:07] about the TCP handshake and establishing
[5:10] connections and TLS encryptions they
[5:13] often border into these
[5:15] layers so they are mostly network
[5:19] engineering concepts of course it's it's
[5:22] good to know about those but if we start
[5:24] exploring those it'll be a rabbit hole
[5:26] and we'll have to cover a lot of
[5:28] Concepts right so what we'll do is we'll
[5:31] focus on the application layer with a
[5:33] brief about you know what happens in the
[5:35] netor layer like as I said HTTP uses TCP
[5:39] and TCP uses something like a 3-way
[5:42] handshake which if you're curious about
[5:44] you can just look up and study more on
[5:47] that now throughout the years we had
[5:49] different versions of HTTP which kept
[5:52] redefining how clients and servers send
[5:54] and receive data right in sttp 1.0 each
[5:58] request opened a new connection this led
[6:01] to inefficiencies since a connection had
[6:03] to be established and closed for every
[6:05] request and response which slowed
[6:07] performance in HTTP 1.1 they introduced
[6:11] something called as persistent
[6:12] connections allowing multiple request
[6:15] and responses over the same connection
[6:17] over the same TCP connection that was
[6:19] established before sending the request
[6:21] which significantly improved performance
[6:23] it also added stuff like chunk transfer
[6:26] encoding and better caching mechanisms
[6:29] in SCP 2.0 they introduced multiplexing
[6:32] allowing multiple requests or responses
[6:34] over a single collection it uses
[6:36] something called binary framing instead
[6:38] of text and supports header compression
[6:40] with Edge pack or and server push
[6:43] allowing servers to send resources
[6:45] before the client requests them now in
[6:47] sttp 3.0 built on quick protocol a
[6:51] transport layer protocol over UDP right
[6:54] instead of TCP it is designed over UDP
[6:56] which improved performance with faster
[6:59] connection establishment reduce latency
[7:01] and better handling of packet loss it
[7:04] also continues to support multiplexing
[7:06] without head ofline blocking which is
[7:08] still an issue in HTTP 2.0 now again
[7:11] that's a rabbit hole if you get too much
[7:13] into the network stuff all we need to
[7:16] remember is that from all these
[7:18] discussions that client and servers
[7:21] established some kind of network
[7:23] connection and messages are sent and
[7:26] received that's all you need to remember
[7:29] for now now that we mentioned message
[7:31] let's look at what HTTP messages look
[7:34] like request messages or response
[7:36] messages a request message is basically
[7:39] the one that is sent by the client and a
[7:41] response message is the one that is
[7:43] received by the client from the server
[7:45] so this is what a request message looks
[7:47] like in HTTP and this is what a response
[7:51] message looks like I intentionally took
[7:53] more complex messages which had more
[7:56] parameters and so that we can cover
[7:58] different different components one by
[8:00] one so on a high level I'll just explain
[8:02] what is what in this right this part
[8:05] this is called a request method this is
[8:07] the resource URL the one we are
[8:09] requesting from the server this is the
[8:11] HTTP version which says we are using
[8:14] HTTP version 1.1 which is the currently
[8:16] the most used one this is the host right
[8:21] which is our
[8:22] domain the front ends domain and these
[8:26] are this all of these things these are
[8:29] called headers right we will talk about
[8:32] headers soon there will be a blank line
[8:34] here after all the headers to signify
[8:36] that the headers are over and body
[8:39] starts this is called a request body
[8:42] some information the client wants to
[8:45] send to a server right and in the
[8:48] response message again we have the HTTP
[8:51] version have the status code and the
[8:55] value of the status code which basically
[8:56] means the status code 200 means okay
[8:59] right and we have again some response
[9:02] headers after that there is a blank line
[9:05] and we have the response
[9:07] body so let's talk about HTTP headers
[9:11] first this is very important since it's
[9:14] the major part of the request here and
[9:16] the responses on a high level what we
[9:18] can see is headers are basically key
[9:20] value pairs key value pairs of different
[9:22] different parameters that is sent over
[9:25] request or received over a response that
[9:28] is the first definition and the next
[9:30] question is why do we need headers why
[9:33] not send the all these values in the you
[9:36] know the URL or we have this request
[9:39] body here why send why create a
[9:41] different section just for sending more
[9:44] information or more met data about the
[9:46] request or the response why create
[9:49] another level of abstraction and in
[9:51] order to understand that let's take a
[9:53] real life example we send Parcels right
[9:56] ciers and we receive them the address of
[9:59] about the phone number of the recipient
[10:02] and different details right the the
[10:04] state the the PIN code and all of these
[10:07] things do we keep it inside the package
[10:11] or do we write it on top and we write it
[10:14] on top why because the one who is taking
[10:19] the parcel from the sender and to the
[10:22] receiver they need to know different
[10:24] informations in order to
[10:26] successfully transmit the package
[10:29] through different modes of transmission
[10:32] and if we kept all those information
[10:35] inside the parcel they have to open that
[10:38] right and which does not make any sense
[10:42] but just for the sake of the example
[10:43] they have to open that and they have to
[10:45] see who is the recipient again and again
[10:47] so let's say another person wants to see
[10:50] the address so again they have to open
[10:52] that so keeping the metadata the address
[10:56] and the information of the recipient on
[10:58] top of the parel uh gives a quick way of
[11:02] checking different metadata about the
[11:04] package sdtp headers can be thought of
[11:06] something like that but they have more
[11:08] uses before we go into the use cases
[11:11] let's see what are some different kinds
[11:13] of headers that we see so as you can see
[11:16] there are a lot of different types of
[11:17] headers so can we categorize them can we
[11:20] categorize them and different types of
[11:21] headers so let's see the first category
[11:24] can be request headers which are sent by
[11:26] the client to the server to provide some
[11:28] kind of information about the request
[11:30] itself it could be user agent which
[11:32] identifies what kind of client is that
[11:35] it is a browser or it is a it is Postman
[11:39] or it is some kind of server or it's a
[11:42] mobile app we have authorization which
[11:44] sends different credentials like bar
[11:46] token to the server to identify the user
[11:49] you have accept headers which provides
[11:52] informations like what kind of content
[11:54] we are expecting whether it is a Json
[11:56] whether it is a text whether it is an
[11:58] HTML file so request headers help server
[12:02] understand the client's environment its
[12:04] preferences and its capabilities then we
[12:07] have General headers which are used in
[12:09] both request and responses which have
[12:12] some metadata about the message itself
[12:15] for example the date of the message and
[12:18] different caching mechanisms like no
[12:20] cache or max age and the connection
[12:24] information whether to keep it alive or
[12:26] to close it so General header have some
[12:29] kind of information about the request
[12:32] message or the response message then we
[12:34] have representation headers which
[12:35] primarily deal with the representation
[12:37] of the resource being transmitted
[12:39] whether it could be a request body or a
[12:42] response message the content type
[12:44] describes the media type of the request
[12:47] or the response it could be Json or it
[12:49] could be HTML the content length describ
[12:52] the size of the resource in bites the
[12:54] content encoding specifies any encoding
[12:57] like G or D flare then we have eag a
[13:00] unique identifier which is mostly used
[13:03] for caching so representation headers
[13:06] provides information about the body of
[13:08] the message or the response ensuring the
[13:10] clients and servers know how to
[13:12] interpret and process request or the
[13:15] response then we have security headers
[13:17] which are used to enhance the security
[13:18] of the request and response by
[13:20] controlling behaviors like content
[13:22] loading cookies and encryption hsts
[13:25] ensures that the client only
[13:26] communicates with the server over https
[13:29] preventing protocol downgrade attack
[13:31] content security policy restricts the
[13:33] sources from which content like
[13:35] JavaScript or css and images can be
[13:37] loaded helping prevent cross site
[13:39] scripting attacks x-frame options
[13:41] prevents the web page from being
[13:43] embedded in iframe mitigating
[13:44] clickjacking attack X content type
[13:46] options ensures that the browser does
[13:49] not try to guess the mime type of the
[13:51] content preventing MIM type sniffing
[13:53] attack that cookie with HTTP only or
[13:55] secure Flags secures cookies by making
[13:58] them inaccessible with JavaScript and
[14:00] ensuring they are sent over https so
[14:02] security headers helps protect the
[14:05] client and server from a variety of
[14:07] attacks by controlling how the browser
[14:09] behaves with resources and enforcing
[14:12] security policies now there are two
[14:14] ideas that we see here while talking
[14:16] about HTTP headers one is
[14:19] extensibility HTTP is highly extensible
[14:23] because headers can be easily added or
[14:25] customized without altering the
[14:27] underlying protocol
[14:29] right we only have to add some kind of
[14:32] metadata and the whole flow of the
[14:34] interaction changes depending on that
[14:37] now headers can be defined and used for
[14:39] various purposes making HTTP adaptable
[14:42] to new technologies and use cases for
[14:44] instance security enhancements as we
[14:46] just talked about headers like strict
[14:47] Transport Security and Force Security
[14:49] connections custom headers developers
[14:51] can create custom headers like X custom
[14:54] header for specific application for
[14:57] their own use cases content negotiation
[14:59] the accept and the accept language and
[15:02] accept encoding headers allows servers
[15:04] to serve different versions of the
[15:05] content depending on the client's
[15:07] preference so the next part is the idea
[15:09] of remote control sgtp headers act as
[15:12] kind of a remote control on the server
[15:14] side they allow the client to send
[15:17] instructions or preferences to the
[15:19] server influencing how the server
[15:22] responds or processes requests for
[15:24] example content Ty negotiations clients
[15:28] can request specific formats using
[15:30] accept header and the server can respond
[15:32] with the appropriate format if the
[15:33] client says I want the HTML format the
[15:36] server sends the HTML and if the client
[15:38] says they want Json then the server
[15:40] sends the Json format then caching and
[15:43] expiration control the server can use
[15:46] headers like cach control or expires to
[15:48] control how long a resource should be
[15:51] cached by the client then authentication
[15:54] the client can authenticate itself to
[15:56] the server through authorization header
[15:58] influencing Access Control decisions
[16:00] right so these provide more capabilities
[16:04] on top of our messages which are very
[16:07] useful in a lot of instances now we have
[16:10] some kind of idea about the headers in
[16:12] HTTP and we will explore them in more
[16:16] depth when we are going through the
[16:18] demos let's move on to the next
[16:19] component of a HTTP message right the
[16:22] HTTP method HTTP methods exist to
[16:25] represent different kinds of actions
[16:28] that a CL client like a browser or an
[16:30] API consumer can request on a server
[16:33] instead of every request doing the same
[16:35] thing methods Define the
[16:38] intent the keyword note here is the
[16:42] intent the intent of the
[16:45] interaction this gives clear semantic
[16:49] meaning to each type of action and it is
[16:52] pretty intuitive in that sense we use
[16:55] get request to fetch some kind of data
[16:57] from the server and it should not modify
[17:00] anything on the server use post to
[17:02] create some data in the server and post
[17:04] request have a body which makes sense
[17:07] because how else would you send the user
[17:08] data to the server then we have
[17:12] patch which is used to update some data
[17:15] for example you have a users profile
[17:17] page where they can update their name
[17:19] and this also has a request body to send
[17:22] the data to the server we also have put
[17:26] which is also used to update data but
[17:29] what sets it apart from patch is
[17:31] whatever data that comes in request body
[17:33] should completely replace the previous
[17:36] instance basically patch can be thought
[17:38] of as an append action or a selective
[17:40] replacement while put is a complete
[17:43] replacement even though a lot of times
[17:45] developers use put when they should be
[17:47] using patch and go against the semantics
[17:51] so the thumb rule is always use patch
[17:53] unless you have a specific use case for
[17:56] put then we have delete method and as
[17:58] the name suggests we use this to delete
[18:01] some kind of resource from the server
[18:03] and one prevalent idea that we have in
[18:07] the context of HTTP methods is the idea
[18:10] of EMP poent and nonm poent and what the
[18:14] idea of important means is these HTTP
[18:18] methods can be called multiple times and
[18:21] we can expect the same kind of result
[18:23] for example we generally consider the
[18:26] methods get or put
[18:30] or
[18:31] delete in the category of it poent
[18:34] methods because just think about it
[18:37] you're trying to fetch some data from
[18:39] the server right it does not matter how
[18:41] many times you fetch it the data should
[18:43] be same you should not be able to modify
[18:46] any kind of data in the server so get is
[18:49] obviously impotent and then we have put
[18:52] because put completely replaces the
[18:54] resource in the server so it does not
[18:56] matter how many times you replace an old
[18:59] with the new data it will the result
[19:02] will be the same right so that is also
[19:04] considered as important then we have
[19:06] delete you can only delete a resource
[19:09] from the server once because after that
[19:11] it is already deleted you cannot perform
[19:13] the action multiple times and expect
[19:15] different results right the result will
[19:17] always be the same the resource can only
[19:19] be deleted once and then we have the
[19:22] idea of nonmutant usually we consider
[19:26] post request to be non important because
[19:30] once you submit a request to create some
[19:33] data let's
[19:34] say uh a user can create a note using
[19:37] your app right they submitted a post
[19:40] request to create a new note and the
[19:43] first time they submit the request the
[19:45] request goes through the response is
[19:46] successful and a new note is created and
[19:50] when they do it a second time we create
[19:52] a new note right there are two different
[19:55] results for the same kind of request so
[19:58] that's why we consider post to be a
[20:00] non-idempotent method because it
[20:03] produces different results for the same
[20:05] kind of request after all the sgtp
[20:08] methods we have one other method which
[20:10] is called the options method and this
[20:12] has a very interesting use case which is
[20:15] used in the course flow right we
[20:18] discussed this before in brief the
[20:22] course flow which is part of the same
[20:25] origin policy which browsers have now
[20:28] options method this method you probably
[20:31] won't use directly as a developer but
[20:34] you will see them once in a while in
[20:35] your browser network tab in pre-flight
[20:38] requests so the options method is used
[20:40] to fetch the capabilities of the server
[20:44] for a cross origin request also known as
[20:47] course which is used because browsers
[20:50] have same origin policy which means by
[20:52] default browsers follow the same origin
[20:55] policy which restricts web pages from
[20:58] making requests to a domain different
[21:01] from theirs different from the one
[21:03] serving the web page and course is a
[21:06] security mechanism enforced by browsers
[21:09] to control how web applications interact
[21:12] with resources hosted on different
[21:14] domains which are cross
[21:16] origin and without course browsers block
[21:21] the request made from a web application
[21:23] running on one origin like example.com
[21:26] to a different origin like API another
[21:29] example.com for security reasons course
[21:31] allows servers to specify who can access
[21:35] their resources and how in a cross
[21:37] origin request there are primarily two
[21:40] types of flows one is a simple request
[21:42] flow and another one is a pre-f flighter
[21:44] request flow first let's look at the
[21:46] simple request imagine our client our
[21:48] frontend is at the Domain example.com
[21:51] and our server is at the Domain api.
[21:54] example.com and we make a get request
[21:57] which looks something like like this
[21:59] this is how the flow looks like the
[22:00] client sends a request the browser
[22:03] automatically adds the origin header to
[22:05] indicate the origin of the request the
[22:07] request uses a simple method which are
[22:09] usually get post or head and then it
[22:13] reaches the server the server checks for
[22:16] the origin header against it C policy if
[22:19] the origin is
[22:21] allowed the server includes the access
[22:24] control allow origin header in the
[22:26] response and it sends the response
[22:28] response the server responds with the
[22:30] resource and includes the necessary
[22:32] course headers for example Access
[22:34] Control allow origin header and this is
[22:36] what the response looks like it has the
[22:38] appropriate course header which the
[22:40] browser looks for while it passes the
[22:42] response it sees that our domain which
[22:45] is the example.com is different from the
[22:47] host domain which is the api. another
[22:50] domain.com and since these two are
[22:53] different the browser checks whether the
[22:55] server's response has this header or not
[22:58] whether it responds with this particular
[23:00] header Access Control allow origin if
[23:03] the server responds with the domain of
[23:06] the client example.com or it could also
[23:09] respond with star which means allow all
[23:12] Origins right if either of those two
[23:15] conditions are true then the browser
[23:17] lets the response go through to the
[23:20] client to whatever the JavaScript client
[23:22] requesting the resource and imagine
[23:25] imagine if the response looked like this
[23:27] the client sent the request the server
[23:29] got the request and assuming the server
[23:32] did not add the corresponding course
[23:35] headers or assuming the server did not
[23:37] allow this particular domain as the
[23:40] client then what the server does it
[23:43] excludes this particular header from the
[23:46] response so the response looks something
[23:48] like this and when the browser finally
[23:50] parses it it sees that it sees the
[23:52] absence of this header and what it does
[23:55] it blocks the this particular response
[23:58] from being passed you will get an error
[24:00] in our console and we will see the error
[24:02] in the network tab as a course error and
[24:06] this is how a simple request flow looks
[24:08] like next we have a pre-lighted request
[24:11] flow for a cross origin request and how
[24:15] does a browser distinguish between a
[24:17] simple request flow and a pre-lighted
[24:20] request flow so these are the three
[24:22] conditions the browser checks before it
[24:25] decides it has to do a PF flight request
[24:28] which basically means it has to do a
[24:30] request before the original request to
[24:32] inquire some stuff to inquire some
[24:35] capabilities and to let the server know
[24:37] about some capabilities right and when
[24:39] does a request qualify as a pre-lighted
[24:42] request one is the method is not get
[24:46] post or head example it is a put request
[24:48] or a delete request and it is a either
[24:51] or situation right it either of these
[24:54] conditions have to be true then it will
[24:55] be considered as a pre-lighted request
[24:58] so the first condition is obviously it
[25:00] has to be cross Surin request which
[25:01] means our domain and the server domain
[25:04] has to be different and the second
[25:06] condition is one of these three and
[25:08] after that it will be a c request and
[25:11] inside that it will be a pre-lighted
[25:13] request so the first condition is it has
[25:15] to be either a put request or a delete
[25:17] request or the request includes some
[25:20] nons simple headers nons simple headers
[25:23] are basically anything apart from our
[25:26] general headers or request headers so
[25:28] one example could be an authorization
[25:30] header or some custom headers right and
[25:33] the third one is or the request has a
[25:37] content type other than application form
[25:41] URL encoded or multiart or text plan
[25:45] these are called General content types
[25:48] or simple content types so if assuming
[25:51] our application our client request the
[25:55] data to be in Json
[25:58] in that case it will be considered as a
[26:00] pre-lighted request and if you are a
[26:02] frontend engineer or a backend engineer
[26:04] you know that mostly we deal with Json
[26:06] data right so most of our requests are
[26:08] considered as a pre-lighted requests
[26:11] these are the three conditions either of
[26:13] them have to be satisfied before we move
[26:16] on before the browser moves on to make a
[26:18] pre-flight request what does a
[26:20] pre-flight request looks like this is
[26:23] when we finally see the use of options
[26:25] method right a pre-flight request is
[26:28] made with an options method and pre-
[26:30] flight request looks something like this
[26:33] it has the method as options it has the
[26:36] appropriate resource URL and the HTTP
[26:39] version it has the host header which is
[26:42] the header of our API the origin the
[26:45] domain of the front end and this header
[26:48] Access Control request method so it is
[26:51] basically asking the server whether this
[26:54] method is supported for this URL or not
[26:57] so it is saying I am making a cross
[26:59] origin request and do you support this
[27:02] put method for this route right and it
[27:06] also asks whether you support this
[27:08] particular header or not if it is needed
[27:11] and the browser sends the options
[27:12] request to the server the request does
[27:15] not include actual data right this does
[27:17] not include any request body or anything
[27:20] it is just a general inquiry to the
[27:22] server about its capabilities and after
[27:26] that if the server is is properly
[27:28] handling course flow if the server
[27:31] supports cross origin requests it
[27:34] responds something like this and if the
[27:36] server does not handle cost request then
[27:39] it won't respond with this and the
[27:42] request will be automatically blocked by
[27:44] the browser and if it does handle it it
[27:47] requests with something like this what
[27:49] it says is this is the status code of
[27:51] the response which means there is no
[27:52] content this is just a general
[27:54] information we use 204 when there is no
[27:57] content then these are the four
[27:59] important headers it responds with the
[28:02] first one is the access control allow
[28:04] origin it says yes I allow the client's
[28:08] domain which is example.com as a cross
[28:10] origin as a valid cross origin request
[28:13] right it can either respond with this or
[28:17] it can respond with a star which
[28:19] basically means I allow all types of
[28:21] clients to make request to me this is
[28:23] the one valid condition it is browser
[28:26] checks it the next is we asked whether
[28:28] you allow put request for this resource
[28:31] or not so the server says yes I allow
[28:33] these two different kinds of methods it
[28:35] is the put method and delete method for
[28:38] this resource for this particular route
[28:41] right and the browser checks it off the
[28:43] next one is we asked whether you allow
[28:45] authorization header and the server says
[28:47] yes I allow authorization header and
[28:49] then it is also checked off and the last
[28:52] one is Access Control maxage what this
[28:54] means is the server says don't make make
[28:58] any more pre-flight request to me right
[29:01] it says these these configs whatever I
[29:03] responded with these will be the same
[29:06] for at least the next 24 hours so you
[29:08] don't have to keep making more
[29:10] pre-flight requests for every route
[29:12] before you send the original request so
[29:15] this saves some bandwidth for both our
[29:18] servers and clients so this is the
[29:19] pre-flight request that the browser
[29:21] makes and the server responds with the
[29:24] appropriate headers the browser checks
[29:25] off all these conditions and then the
[29:28] browser sends the final request which is
[29:30] the original request that the client
[29:32] wanted to make and the server responds
[29:34] according to the original request with
[29:36] whatever the operations are required
[29:39] this is how the typical course flow
[29:41] looks like and now that we understood
[29:43] the theory let let's look at a real demo
[29:46] okay now before we start let me make
[29:49] this clear that we won't be looking at
[29:51] any code because as I said we are
[29:54] learning from first principles and the
[29:57] rule for that is
[29:58] we try to understand the concepts first
[30:01] how the underlying mechanism Works
[30:03] before we dive into code before we
[30:06] understand the how but first we have to
[30:09] understand what for all these demos that
[30:12] we are going to do in this video and and
[30:14] all the other videos in this series we
[30:16] won't be looking at any code it does not
[30:19] matter what language the server is
[30:22] written in what framework it is written
[30:24] in I'll explain what I am changing in
[30:27] the server what I have done in the
[30:28] server for all it matters it can be
[30:30] implemented in any language that's that
[30:33] and this is a tool it's called burp suit
[30:38] and it is used by ethical hackers if you
[30:41] may it has a lot of features as you can
[30:44] see but primarily what we are going to
[30:46] use it for is HTTP intercepting or
[30:50] visualizing HTTP traffic and it offers a
[30:54] quite a nice set of features for that
[30:56] with that what I have here is I have a
[31:00] simple front end app again it could be
[31:02] in any language and what I want to show
[31:05] is one for our course flow one is the
[31:08] simple request and one is the pre-light
[31:11] request and how they look like in actual
[31:14] browser environment so let's fire the
[31:18] first simple
[31:20] request okay so we got this response
[31:23] that we are rendering here and let's
[31:25] inspect the request and response for now
[31:28] right if you go here this is what the
[31:32] request and response looks like right we
[31:35] already took a look at all these
[31:36] components right the method and the URL
[31:39] and all these headers and the response
[31:42] the status code and the response headers
[31:44] the response body so let's focus on the
[31:47] course here what is the first parameter
[31:49] for a request to be considered as a
[31:51] cross origin request by the browser the
[31:54] first thing is the origin so this is our
[31:57] local host file
[31:58] 173 and the host right this is our apis
[32:04] which is running on the port 3,000 of
[32:06] Local Host since the host and the origin
[32:10] are running on different ports in Local
[32:14] Host by the browser this is considered
[32:17] as a cross origin request and according
[32:20] to the same origin policy we can only
[32:22] make request from Local Host 5173 to
[32:24] Local Host 5173 right since we not it is
[32:29] considered as a cross origin request the
[32:31] headers to focus here is origin header
[32:34] let me minimize
[32:37] this so the the headers to focus here is
[32:40] the origin header which is our origin
[32:43] the front end origin and the host the
[32:46] domain or the port that you want to
[32:49] connect to which is the apis right for
[32:52] the request these are the two important
[32:54] headers now let's go to the response now
[32:57] the thing to f Focus here is this header
[32:59] right as I had explained the browser
[33:02] makes a cross origin request and when it
[33:05] gets the response it checks whether it
[33:07] has the access control allow origin
[33:10] header or not or whether it has the
[33:13] appropriate port or the domain so it has
[33:16] the front ends Port right the
[33:19] 5173 or it could also have star so in
[33:22] that case the browser lets the response
[33:25] through and and it does not block it
[33:27] since according to the core sets this
[33:31] response is now expected right this
[33:33] response is now allowed and now that's
[33:36] why we are able to get the response and
[33:38] now we are able to render it in our
[33:40] front end right let's see what happens
[33:43] if you remove this header like this
[33:46] Access Control allow origin header from
[33:48] the server for a simple request let me
[33:51] just go and make this change okay I have
[33:53] went ahead and made the change in the
[33:55] server now it won't return the appri
[33:57] corer Access Control allow origin Let me
[34:00] refresh
[34:01] this and let's clear this history so
[34:04] that we can focus on the particular
[34:06] request now let's fire the same request
[34:08] again and before we do let's disable
[34:10] caching so that we can see what a new
[34:14] request looks like right so let me fire
[34:16] this the browser blocked this response
[34:19] right it says course error and why let's
[34:22] inspect this request and response so
[34:26] here if you see we have a cross origin
[34:29] request because our origin is 5173 and
[34:32] the host is 3001 and the server does not
[34:37] return an access control allow origin
[34:39] header right because we removed it and
[34:41] for that reason the browser has blocked
[34:44] the request because of course error so
[34:47] this is how the simple request flow
[34:49] looks like and now let's move on to our
[34:51] pre-lighted request right okay I have
[34:53] gone ahead and enabled the course again
[34:55] so that we can test the pre-flight
[34:57] request flow okay let me fire
[35:02] this all right as you can see here the
[35:06] first request that went through was the
[35:08] options request right the pre-flight
[35:11] request and then the original request
[35:13] went through let's look at them one by
[35:15] one how the whole flow looked like okay
[35:18] for the pre-flight request as we have
[35:20] already discussed the method was options
[35:23] and it is a cross origin request because
[35:26] the referrer and the origin are
[35:29] different ports right and for
[35:32] that what the server responded with it
[35:35] responded with status code 204 no
[35:38] content because it is just a general
[35:40] inquiry right pre-flight requests are
[35:42] General inquiries they don't have
[35:44] request bodies or response bodies and
[35:47] the server responded with Access Control
[35:49] allow origin with the front ends domain
[35:53] or Port right this makes the browser
[35:56] allow the response wants to go through
[35:58] that is the first condition and before
[36:01] that let's see why a pre-flight request
[36:03] was fired right why why this was not
[36:05] considered a simple request he
[36:07] investigate the original request what
[36:09] was the conditions it is not a simple
[36:11] method which is get post or head right
[36:14] that is that was one of the conditions
[36:16] so it is already satisfied but let's
[36:18] look at others it also has a
[36:20] authorization header that also counts it
[36:22] out of a simple request right that is
[36:25] the second one and the third one is the
[36:29] content type is application Json and it
[36:31] is sending a Json request body right all
[36:34] the three conditions are satisfied but
[36:36] even if one of them was satisfied it
[36:39] would have still fired a pre-flight
[36:40] request for this let's go back to our
[36:43] options pre-light request analysis the
[36:46] first one was it allowed the client's
[36:49] domain so that the browser lets the
[36:51] response to go through the second
[36:54] one Access Control allowed methods so
[36:57] the server says all these methods get
[37:00] post put delete these methods are
[37:02] allowed for the server it lets the
[37:04] client know the capabilities of the
[37:06] server the third thing is Access Control
[37:09] allowed headers it says these are the
[37:11] two headers which are not simple headers
[37:14] that are supported by the server which
[37:16] is the content type and authorization
[37:19] since the client asked for them if you
[37:22] look at this Access Control request
[37:25] method put the client is asking with the
[37:28] pre-flight request whether the put
[37:29] method is allowed or not and whether the
[37:32] these two headers authorization and
[37:34] content type these two headers are
[37:37] allowed or not so for that the server is
[37:39] responding with these headers it says
[37:42] get post put delete is allowed it also
[37:44] says content type and authorization is
[37:46] also allowed we have also set the max
[37:48] age for the access control to zero for
[37:51] testing purposes right because if you
[37:53] cach this for let's say 5 minutes then
[37:56] pre-flight request be fired that's why
[37:59] this is used for and the content length
[38:01] is zero because there is no content
[38:03] since the pre-flight request was
[38:05] successful it returned 204 it is a
[38:08] success status code the browser let the
[38:10] response go through and it fired the
[38:13] original request it is the put method
[38:15] and this is the original request it has
[38:18] put method the resource URL the origin
[38:22] and the authorization header the host
[38:25] the request body and it responded with a
[38:29] response body right and that's how the
[38:32] pre-flight request flow looks like so
[38:34] the simple request and the pre-flight
[38:36] request flow combined they make the
[38:39] whole course flow and this is all you
[38:42] have to understand how course Works
[38:44] behind the scenes and why these headers
[38:46] are important and how browsers react to
[38:50] them okay moving on the next component
[38:53] that I want to cover is response codes
[38:55] this part this 200 okay what are these
[39:00] and why are they needed HTTP response
[39:03] codes exist to communicate the result of
[39:05] a request in a standardized way know you
[39:08] can just look at the response code and
[39:10] see whether the request was successful
[39:13] or not or what is the state of the
[39:15] server without looking into the body or
[39:18] without judging from the response
[39:19] message that okay so if the request was
[39:22] successful then I would have expected
[39:24] this structure if the request was
[39:25] unsuccessful then I would have expected
[39:27] this structure if the server crashed
[39:29] then I would have expected a null object
[39:32] right we don't have to make those
[39:34] decisions we can judge by these status
[39:37] Cotes so they quickly inform the client
[39:40] whether the request was successful
[39:42] resulted in an error or requires further
[39:45] action they also help clients handle
[39:47] errors by providing specific codes to
[39:49] identify the problem for example
[39:51] unauthorized access will return 401 so
[39:54] now the clients can check whether it is
[39:56] 40 one and it can log the user out
[39:59] saying you have to log in again right
[40:01] those kinds of actions they can be
[40:03] judged with response codes or imagine
[40:06] let's say it was a bad request error
[40:08] because of some invalid value through a
[40:10] form submission then the client can ask
[40:13] their user to make changes to their form
[40:16] submission and resubmit right depending
[40:18] on those status code which was like 400
[40:21] also standardization HTTP response codes
[40:24] are standardized across all web services
[40:26] enabling consistency in how servers
[40:29] communicate with different clients
[40:31] regardless of the platform or language
[40:34] used it does not matter whether you are
[40:36] making a server in python or golang or
[40:38] rust or JavaScript or Ruby you have to
[40:42] follow this standard if the request was
[40:44] successful you have to return to 200 if
[40:46] the if you created something you have to
[40:48] return to1 these are the standards and
[40:50] you have to follow them now before HTTP
[40:53] status course clients would have to
[40:54] guess the outcome of a request based on
[40:56] the content of the response as I said
[40:58] leading to inconsistencies and
[41:01] inefficiencies HTTP status code solve
[41:03] this by providing a universal language
[41:05] that all clients and servers understand
[41:08] streamlining interactions and error
[41:10] handling on a high level response codes
[41:12] are three-digit numbers they could
[41:14] either start with 1 2 3 4 or five and
[41:19] depending on the starting digit we
[41:21] categorize them as different level of
[41:24] errors or different types of errors on a
[41:26] high level
[41:27] the digits starting with one are
[41:30] informational responses two are success
[41:33] responses three are redirection five are
[41:35] server errors four are client errors
[41:37] response codes starting with one this
[41:40] code is sent by the server to indicate
[41:42] that it has received the headers and the
[41:44] client can proceed to send the request
[41:46] body and when is it used commonly used
[41:49] in large uploads the client sends the
[41:51] headers first and if the server is okay
[41:54] with the request it sends a 100 Contin
[41:56] so the client can send and the rest of
[41:58] the body also there is which is which is
[42:01] used for switching protocols right we
[42:03] have a use case for that this indicates
[42:05] that the server is switching protocols
[42:07] as requested by the client such as
[42:09] upgrading from HTTP to websocket this is
[42:12] not the mostly used response codes that
[42:15] you will encounter on your day-to-day
[42:16] life so let's focus on these four which
[42:19] you'll see a lot of times especially 2 4
[42:22] and 5 200 series as you know are used
[42:26] for success responses and under that we
[42:29] have three mostly used ones one is
[42:32] 200 and
[42:34] 2011 and 204 200 is the most common code
[42:38] it indicates that the request was
[42:40] successful and the server is returning
[42:42] the requested resource or performing the
[42:44] requested action for example successful
[42:47] get request where a resource is
[42:48] retrieved
[42:50] 2011 it indicates that the request has
[42:52] been fulfilled and resulted in a
[42:55] creation of a new resource for example
[42:57] post request or new form submissions
[42:59] that's where servers use this response
[43:02] to indicate that the a new resource has
[43:04] been
[43:06] created then we have 204 that we just
[43:09] saw in a course flow when we send
[43:11] options request a pre-flight request and
[43:14] the server responds with 204 saying that
[43:17] there is no content but these are the
[43:18] information in the form of headers this
[43:20] also indicates that the request was
[43:22] successful but there is no content we
[43:25] also sometimes use it for delete delete
[43:27] request right the client makes a delete
[43:29] request you delete the particular
[43:31] resource but the server says okay I've
[43:33] deleted it but there is no content to
[43:35] return right you can just assume that
[43:37] the request was successful then we have
[43:39] 300 and in 300 the mostly used ones are
[43:43] 31
[43:45] 302 and
[43:47] 304 301 means moved
[43:51] permanently which means the requested
[43:54] resource has been permanently moved to a
[43:56] new UR URL and the future request should
[43:59] use this new URL for example let's say
[44:02] initially you had a route called
[44:05] user and eventually you decided to move
[44:09] that route to slash person so in order
[44:12] to maintain backwards compatibility so
[44:14] that old users or old applications that
[44:18] are still using this route don't break
[44:21] what you do is you add a 301 response
[44:24] for this routes and read direct then to
[44:28] the/ person route so it is a permanent
[44:31] redirect the next one is 302 which means
[44:34] temporary redirect the requested
[44:36] resource is temporarily located at a
[44:38] different URL but the client should
[44:40] continue to use the original URL for
[44:42] future request so when do we use this
[44:44] let's imagine you are running a campaign
[44:46] or something and for those couple of
[44:49] hours you want to redir redirect a
[44:52] particular route to a new route for
[44:55] catching new traffic or showing a
[44:57] different UI or something like that but
[44:59] you don't want to stick to that right
[45:02] you want to revert the changes so you
[45:04] want to say to the client that for for
[45:06] now I'm making a redirect but later on
[45:09] you should use the original route only
[45:11] and then we have
[45:13] 34 which says not modified it indicates
[45:16] that the resource has not been modified
[45:19] since the last time the client requested
[45:21] it and this we will see soon in a bit in
[45:24] a uh when we explore our caching demo
[45:27] and when do we use it this is mostly
[45:29] used in conjunction with conditional get
[45:31] request to allow efficient caching right
[45:33] when we are using e tax to let the
[45:35] client know that the uh response is not
[45:38] modified it should use the cached one
[45:40] only instead of downloading the new
[45:42] response so it just says that it is not
[45:44] modified so you should keep using your
[45:46] old response the cach response then we
[45:50] have the 400 series errors and as a
[45:52] backend engineer I think you will mostly
[45:55] deal with these errors because these are
[45:58] the client errors or errors that are
[46:00] triggered because of something some
[46:03] behavior from client so let's see what
[46:06] are the common ones the first one is
[46:10] 400 and what this means is it says bad
[46:14] request and when does it Trigger or when
[46:17] should we fire it for example when the
[46:19] client sends invalid data or illogical
[46:22] data or something related to data right
[46:25] for example you are expecting a number
[46:27] and the client sends an array or a
[46:30] string right you are expecting an email
[46:32] but the client sends a phone number
[46:34] something like that it's a bad request
[46:37] that's what it says and you're letting
[46:39] the client know that there is something
[46:40] wrong with your request format so fix it
[46:43] and make a new request the next one is
[46:46] 401 which is which means unauthorized
[46:49] when should you fire this when a request
[46:51] requires authentication but the client
[46:53] has either failed to provide valid
[46:55] credentials or is not authenticated at
[46:58] all so let's say you are expecting a JWT
[47:01] token and either if the JWT token has
[47:05] expired or if the client has not send
[47:07] the token in the first place so in those
[47:09] scenarios you want to say that you are
[47:11] unauthorized that's when you respond
[47:13] with this status code 401 next up we
[47:16] have
[47:17] 403 and it says forbidden which means
[47:21] the server understood the request but it
[47:24] refuses to authorize and this can happen
[47:27] even if the client is authenticated for
[47:29] example when a user tries to access a
[47:31] resource they don't have permission to
[47:33] access so let's say you are user a and
[47:35] you are trying to delete a resource of
[47:37] user B so that's when the server says
[47:40] you don't have the necessary permissions
[47:42] to perform this action so you are
[47:44] forbidden 403 next up we have 404 and it
[47:48] means not found I think this is the most
[47:50] famous status code 404 this is fired
[47:53] when the client requests a resource that
[47:55] is unavailable
[47:57] either because the URL is incorrect or
[47:59] the resource has been deleted so in
[48:02] those cases the service is 404 it is not
[48:04] found then we have 405 which means
[48:07] method not allowed when does it get
[48:10] fired when an invalid HTTP method is use
[48:13] such as trying to put to a resource that
[48:16] only accepts get or post this often
[48:18] happens because of typos right we are
[48:21] working on front end and instead of
[48:23] doing a put request we do a patch
[48:25] request or instead of doing a post
[48:27] request we do a put request so in those
[48:29] scenarios server says 405 which means
[48:31] method not allowed then we have
[48:34] 409 which means conflict this has a
[48:38] number of use cases one of which we can
[48:41] imagine is let's say in your app you are
[48:43] allowing users to create folders right
[48:47] and the condition is the folder names
[48:50] has to be unique they cannot create two
[48:52] folders with the same name when they try
[48:54] to create a new folder when they submit
[48:56] a post request you check whether the
[48:58] folder is already existing or not if it
[49:01] is you can respond with this error 409
[49:04] conflict so the client will understand
[49:06] that a folder with that name already
[49:08] exists and it should try with a new
[49:11] folder name right it means conflict and
[49:14] at last we have 4 to9 which means too
[49:18] many requests and this is mostly used
[49:21] when we are trying to rate limit uh the
[49:23] client's request rate limit basically
[49:25] means if client tries to make too many
[49:28] requests in a particular interval let's
[49:31] say in your server you have configured
[49:33] it to allow at most 60 requests for a
[49:38] client in 1 second and if the client
[49:40] tries to exceed that you can respond
[49:43] with this response code which ISS 429
[49:46] too many requests okay let's move on to
[49:49] the 500 series and we have the most
[49:51] famous one which is the 500 which means
[49:55] internal server error this is often used
[49:58] for unexpected conditions in server
[50:00] something some process broke or some
[50:03] exceptions were raised which were not
[50:06] handled in the server so something
[50:08] unexpected happened at the server so
[50:11] instead of you know just returning a
[50:13] empty response or just breaking or
[50:16] hanging the request we respond with 500
[50:19] internal server errors the client knows
[50:21] that something went wrong with the
[50:22] server then we have 501 which means not
[50:25] implemented for example example when the
[50:27] server does not support the requested
[50:29] HTTP method or functionality but it
[50:32] plans to edit soon so that's when we add
[50:35] a 501 which means currently it is not
[50:37] supported it might be in the future
[50:40] right so we are trying to get that
[50:42] intention through to the client so that
[50:45] it is not implemented yet then we have
[50:48] 502 right it means bad gateway we
[50:52] usually see this in Proxes like NX it
[50:55] means when a server acts as a proxy like
[50:57] in a load balance system or reverse
[50:59] proxy and Upstream server returns an
[51:01] invalid response so that's when 52 is
[51:05] returned this is not something we uh
[51:08] return intentionally this is handled
[51:09] mostly by Proxes and load balancers then
[51:12] we have
[51:13] 503s which means service unavailable
[51:17] when the service is down when the
[51:18] service is temporarily unable to handle
[51:21] the request such as during high traffic
[51:23] or when it is going maintenance so
[51:26] that's when you return 503 to let the
[51:28] client know that the service is
[51:30] unavailable right now and it should try
[51:33] again later at last we have
[51:36] 504 which means gway time out it is
[51:40] similar to 502 but this specifically
[51:43] means that the Upstream server failed to
[51:46] respond within timeout period let's say
[51:49] you have you're using enginex and
[51:51] enginex could not get a response from
[51:53] our original server which is running
[51:55] behind it so that's when ninx responds
[51:58] with 504 Gateway timeout that it did not
[52:00] receive any response from our original
[52:02] server that's why it says timeout okay
[52:05] that's all that's pretty much all the
[52:07] response codes you need to know to work
[52:09] with
[52:10] 95% of use cases now in order to
[52:13] solidify our understanding let's look at
[52:16] a quick demo where we look at some of
[52:18] these responses okay now again we have a
[52:21] friend end app for this demo where we
[52:24] are trying to emulate some of the
[52:26] response resp CES and there is a server
[52:28] running which will respond with
[52:29] different status codes right okay so
[52:33] what we'll do is let's just fire all of
[52:35] these requests then we will examine what
[52:37] the responses look
[52:39] like so let me go
[52:41] ahead
[52:44] and
[52:45] okay
[52:47] created this one one
[53:01] all right we have fired all these
[53:03] requests let's go through one by one so
[53:05] as you can see we have all these options
[53:08] request before each original request
[53:10] because because these are cross original
[53:12] requests the browser need to do
[53:14] pre-flight request to support those
[53:16] let's go through all the original
[53:17] requests one by one to see what are the
[53:19] responses looks like okay the first one
[53:21] was 200 okay as I said this is a
[53:25] successful respon
[53:27] which means request was successful right
[53:29] the status code is 200 and the next one
[53:33] is a post request which says 2011 which
[53:37] means created and This Server response
[53:40] even though it is a mock request and a
[53:42] mock response this is what usually it
[53:44] looks like the resource was created
[53:45] successfully and and the status code is
[53:47] 2011 then we have 401 bad request says
[53:53] bad request missing required
[53:55] data then we have have then we have 401
[53:58] which means unauthorized which which
[54:01] typically means either you have not
[54:02] included the token the JWT token or the
[54:06] cookie or whatever authentication
[54:08] mechanism you're using whether you are
[54:10] not you have not included that or even
[54:13] if you have it has expired or it is not
[54:16] valid anymore next we have forbidden
[54:19] which means you're trying to perform
[54:22] some action which are not authorized to
[54:24] do right that's why it says 40 through
[54:26] forbidden you do not have access next up
[54:29] we have 404 which means not found and
[54:32] the server says something like not found
[54:34] the requested resource could not be
[54:36] found next we have 409 conflict which is
[54:41] resource already exists so this could
[54:43] happen when as our previous example
[54:46] maybe you already have a folder and
[54:47] you're trying to create a folder with
[54:49] with the same name again so that's why
[54:51] the server says resource already exists
[54:53] right then we have internal server
[54:58] error which is 500 and the server just
[55:01] says internal server error without
[55:03] letting the client know too much of the
[55:05] information for security reasons then we
[55:08] have 503 service unavailable please try
[55:11] again later right that's pretty much
[55:13] covers most of the status Cotes that we
[55:16] have discussed and that we saw in this
[55:19] demo okay moving on let's explore
[55:22] another interesting concept HTTP caching
[55:24] what does http caching mean HTTP caching
[55:27] is a technique to store copies of
[55:29] responses for reuse reducing the need to
[55:32] repeated request to the server this
[55:33] improves load time reduces uh bandwidth
[55:37] and decreases server load right because
[55:39] the client does not need to download a
[55:41] lot of data and the server does not need
[55:42] to send a lot of data if the data is not
[55:45] changed this client can just reuse the
[55:47] old data right that's what caching means
[55:49] reusing the old data if the data is not
[55:52] changed in order to understand this
[55:54] let's just go through a demo instead of
[55:56] of going it theoretically how it looks
[55:58] like practically in a browser
[56:00] environment okay let's go to the request
[56:03] cycle and understand how caching works
[56:06] by following the trail let let me just
[56:09] do a refresh so when we first render the
[56:12] page we are doing a fetch operation so
[56:14] let's start from there okay we fired all
[56:17] these requests and what you want is the
[56:19] last one right because these are just uh
[56:23] JavaScript files and CSS and stuff okay
[56:26] okay what happened in the last request
[56:30] Let's see we did a get request to this
[56:33] endpoint API resource and there is
[56:36] nothing else in the request headers that
[56:38] we should focus on right now right let
[56:41] come let's come to the response what did
[56:43] the server respond with the first
[56:45] important thing is this one cache
[56:48] control what it says is you should
[56:51] maintain the cash for this resource for
[56:55] maximum 10 seconds right this is the
[56:57] first important header the next is e tag
[57:01] e tag is basically a hash so for the
[57:05] sake of this example we are using a
[57:07] random number but eags are usually
[57:10] hashes which are computed from a
[57:12] response for example the server might
[57:14] have taken this response hashed it and
[57:17] sent us that hash in the form of E tag
[57:20] right and we will see what is the use of
[57:22] that in the next request the next
[57:24] important header is last modified with
[57:27] this what the server is trying to say is
[57:29] this is the last time this request was
[57:31] modified and judging from this time and
[57:34] date we can decide whether we should use
[57:36] the old resource the cash resource or
[57:39] request for a new one these are the
[57:41] three important headers that we are
[57:43] going to use for caching okay so that is
[57:47] the initial request and in this request
[57:49] the server responded with a 200 along
[57:52] with the requested resource whatever
[57:54] that is we won't focus on that we are
[57:56] just seeing there is a response body all
[57:59] right what happens when we do a fetch
[58:02] operation for the same resource right
[58:04] let's do a
[58:09] fetch okay what happened here let's look
[58:12] at the response let's focus on the
[58:15] request first we are again doing a get
[58:18] request to this end point and now the
[58:21] headers to focus in the request is this
[58:24] these two headers if none match and if
[58:28] modified since what we are trying to say
[58:31] to the server is if the E tag the hashed
[58:33] version of the response object the E tag
[58:37] of the requested resource is not the
[58:39] same as this one which we have with us
[58:41] in the browser or if the request has
[58:44] been modified after this which means we
[58:47] have the outdated version right we are
[58:49] saying if the eag does not match or if
[58:53] the request has been modified after this
[58:55] then send us a new resource then send us
[58:58] the updated resource otherwise I will
[59:00] just use my cach version which I have
[59:03] with me in the browser cache and to that
[59:05] what server says is it responds with 304
[59:09] not modified and we just talked about
[59:12] different response codes right and 304
[59:14] meant the requested resource has not
[59:17] been modified ever since what the server
[59:19] did was it checked the if none match
[59:21] header which is which is the eag and it
[59:24] also checked the last modified and since
[59:27] the resource matched either the eag or
[59:30] the last modified it send the client a
[59:34] 304 response which means the requested
[59:37] resource has not been modified ever
[59:39] since from the last time you fetched it
[59:41] so you can use you can go ahead and use
[59:45] your cast version let's update the
[59:46] resource for now let's clear
[59:49] this and let's fire an update
[59:54] resource okay what what happened here
[59:57] let's explore the first request okay
[60:00] ideally we should have done a patch
[60:02] request or put request but for the sake
[60:05] of this example again we just fired a
[60:08] request a post request okay we updated
[60:10] the resource and the server responded
[60:12] with 200 okay and it also sent us a new
[60:14] e tag right 2943 and after that the
[60:19] client did a new get request in this as
[60:22] you can see the client sent the old dag
[60:25] which which was 3141 our cast version so
[60:29] client did a get request with the old
[60:32] eag and the last modified sense to the
[60:35] server and the server responded with 200
[60:37] instead of 304 because the resource has
[60:40] been modified after that right because
[60:42] we did a update resource request and the
[60:46] server responded with 2943 which is the
[60:50] updated e tag the last modified Etc and
[60:54] let's go ahead again do a fet
[60:59] request okay and what do we have here we
[61:03] are again using the eag that was just
[61:05] provided by the server in this request
[61:08] right this was 200 and the server
[61:12] provided as with a new e tag we are
[61:14] using that e tag and the last modified
[61:17] value and we are doing another get
[61:19] request so the server checked it again
[61:21] and since it is the latest version of
[61:23] the resource it again responded with 304
[61:25] for not modified so this is how you
[61:29] handle caching using the HTTP protocol
[61:31] using different headers in server and
[61:34] client even though in a production
[61:36] setting it gets a lot complicated
[61:38] because the server has to manually
[61:40] Implement and manage all these e tags
[61:43] and if by mistake forgot to update an e
[61:45] tag right then the client will continue
[61:48] to use the cast version with the
[61:50] outdated resource which is not a good
[61:52] idea nowadays we have better Solutions
[61:55] for caching right for example react
[61:58] query which is a complete client side
[62:00] caching so the client has the complete
[62:03] power over when it wants to use a cach
[62:06] resource and when it wants to refetch
[62:09] right at what interval and all these
[62:12] powerful capabilities which is in my
[62:14] opinion a much better solution compared
[62:17] to the traditional HTTP based caching
[62:20] but it is good to know that we have this
[62:23] option if our use cases simple enough
[62:26] then we can go ahead and use HTTP based
[62:29] caching moving on another important
[62:32] topic that usually comes up in client
[62:35] server model in HTTP is content
[62:38] negotiation we already looked at some of
[62:40] these headers for example accept the
[62:43] content type application gson Etc so
[62:47] this is an important topic to understand
[62:49] how clients and servers exchange
[62:52] information about different types and
[62:55] and coding and representation of the
[62:57] content this is basically a mechanism
[63:00] using which client and server agree on
[63:03] the best format to exchange data the
[63:06] client can indicate its preferred format
[63:09] like Json or XML or HTML and the server
[63:13] will try to respond with a compatible
[63:15] format or if not available a fallback
[63:18] format that is the whole idea to look at
[63:20] a high level we have generally three
[63:22] types of content negotiation one is a
[63:25] med type which means the client
[63:27] specifies the desired format through the
[63:29] accept header which is application Json
[63:32] or XML then we have the language
[63:35] negotiation the client requests content
[63:37] in a specific language using the accept
[63:40] language header uh it could be English
[63:43] or Spanish then we have encoding
[63:45] negotiation right the client specifies
[63:49] which encoding it supports using the
[63:51] accept encoding header like gz or
[63:54] deflate and the server responds with
[63:58] that compression format we have a topic
[64:00] which is HTTP compression which is also
[64:03] part of this topic only so we will
[64:05] quickly see that also in the demo that's
[64:07] the whole idea and let's just jump into
[64:09] the demo to understand how it works and
[64:11] again there is a server running which
[64:13] will help us understand different types
[64:15] of content negotiation and this is a
[64:17] frontend client through which we will
[64:19] communicate with our server so let's
[64:21] just try out different types of requests
[64:24] and we'll see how the headers differ and
[64:26] how the responses differ depending on
[64:28] the types of headers the client is
[64:29] sending okay let's first just try the
[64:32] default one which is which is a language
[64:34] is English the format is Json and the
[64:38] preferred encoding is jip so let's do F
[64:41] FD source and this is what the request
[64:43] and response looks like okay so it was a
[64:47] get request to this
[64:50] endpoint and what we said is the
[64:53] language we are saying is English we are
[64:56] sending that information using the
[64:58] accept language header that we prefer
[65:01] the English language then what we are
[65:03] saying is the format is Json right we
[65:06] send that with accept application Json
[65:09] and there is the encoding header right
[65:12] that we are saying accept encoding the
[65:15] browser supports these kinds of
[65:17] encodings right JZ defl VR and zsd so we
[65:21] said we are expecting English and in
[65:23] Json format so this how this is how the
[65:27] server responded it it is sending us a
[65:29] Json
[65:31] and it is in English so let's trve one
[65:34] thing let's make it to Spanish and see
[65:37] how the response
[65:38] differs I made it Spanish and add did
[65:42] another
[65:43] fetch okay so let's see how this differs
[65:46] in this the only thing that changed was
[65:49] instead of accept language English in
[65:51] the header the client said accepted
[65:53] language is Spanish so depending on on
[65:55] that the server was able to update the
[65:58] response so instead of sending it in
[66:00] English since the client prefers Spanish
[66:02] the server responded with Spanish and
[66:05] what if we change the format from Json
[66:08] to XML and we do a
[66:11] Fetch and we look at this what change
[66:14] here we are saying we accepted format is
[66:17] XML and the accepted language is Spanish
[66:21] this is the XML format and the language
[66:24] is Spanish and on a high level this
[66:27] these are the benefits of using content
[66:29] negotiation based headers right the
[66:30] client can let the server know what are
[66:33] its preferences whether it is the data
[66:36] format or the language of the data and
[66:39] depending on that the server can decide
[66:42] to send according to that format it can
[66:45] make the life of the client Easier by
[66:47] sticking to the preferences those are
[66:49] the primarily two type of content
[66:51] negotiations while we are discussing
[66:54] content negotiation there is one
[66:56] interesting topic which falls under the
[66:57] same umbrella which is HTTP based
[67:00] compression it could be either gzip
[67:01] deflate or other formats right so let's
[67:05] look at why do we need compression and
[67:08] how does it work so now what I've done
[67:10] is I've gone ahead and replace the Json
[67:13] response with a very large file file of
[67:15] 11,000 entries now let's file the
[67:22] request okay this is the response
[67:25] response and the size is 3.8 M since
[67:28] it's a very large file and let's look
[67:32] how the response looks
[67:35] like this is what it looks like because
[67:38] we are compressing the file on the
[67:40] server side with gzip encoding right
[67:43] here it says content encoding is gzip
[67:46] because the client says it accepts
[67:49] encoding of gzip one of the encoding
[67:52] formats now why do we use it to show
[67:55] that let me just go and disable
[67:58] compression in the server side okay and
[68:01] now that I have disabled the compression
[68:02] let's fire the same request
[68:09] again and as you can see the significant
[68:12] increase in the size it's the same file
[68:15] right it's the same file with 11,000
[68:17] entries and because we are using
[68:19] compression the file size was 3.8 MB and
[68:22] now that we have disabled it the file
[68:25] size becomes 26 M that's a huge increase
[68:29] in size and imagine every client having
[68:32] to download that file it it it caes a
[68:35] lot of based of bandwidth and that is
[68:37] why we need compression so that if the
[68:40] response size is very large we can
[68:43] compress it to a format and on the
[68:46] client side the browser can decompress
[68:48] it and it will get the same response and
[68:51] this is another important topic which we
[68:55] won't really work with it's good to know
[68:58] that it exists behind the scenes in the
[69:00] early days of HTTP specifically HTTP 1.0
[69:04] each request response cycle required a
[69:06] separate connection to the server now
[69:09] this created inefficiencies since
[69:11] establishing and closing TCP connections
[69:14] is resource intensive and slow to
[69:16] address this persistent connections were
[69:19] introduced in HTTP 1.1 now with
[69:21] persistent connections a single TCP
[69:24] connection can be reused for for
[69:25] multiple requests and responses avoiding
[69:28] the overhead of opening and closing a
[69:30] collection for every interaction and for
[69:34] achieving that they introduced this
[69:36] header called keep alive keep alive is
[69:40] the mechanism that enables persistent
[69:42] connections it allows the client and
[69:45] server to reuse the same connection for
[69:47] multiple request responses until one of
[69:50] them decides to close it so what are
[69:51] some key points to remember here in sttp
[69:54] 1.1 connections are persistent by
[69:57] default we won't have to do anything
[69:59] explicitly about them meaning they
[70:02] remain open for further requests unless
[70:04] explicitly closed and multiple SB
[70:07] request and responses can be sent over a
[70:09] single connection this reduces latency
[70:12] and saves resources as fewer connection
[70:14] need to be established now the second
[70:16] thing is the keep alive header while
[70:19] persistent connections are default in
[70:21] HTTP 1.1 the connection keep alive
[70:24] header is it's still sometimes used to
[70:26] explicitly ask the server to keep the
[70:29] connection open this header can also
[70:32] include option like how long the
[70:33] connection should remain open with a
[70:36] timeout or how many requests can be sent
[70:38] before the connection is closed with the
[70:41] max value now the third thing is when
[70:43] connection is set to close and when that
[70:46] is specified the connection is closed
[70:48] after the response is sent this is the
[70:51] behavior in HTTP 1.0 by default and it
[70:53] can still explicitly enforced in HTTP
[70:56] 1.1 that is some amount of information
[70:59] you just have to understand but you
[71:01] usually won't be working with them the
[71:03] default values work fine one last topic
[71:05] that I want to cover is handling large
[71:08] request and responses how server takes
[71:12] in large request like Files video files
[71:15] image files audio files any kind of file
[71:17] which are very large compared to our
[71:20] typical Json and how client can receive
[71:23] large responses in the same way so let's
[71:26] just jump into the demo and see how it
[71:29] usually works now here we have two
[71:31] examples in one we will see how clients
[71:35] can send large request to the server and
[71:38] in the second one we'll see how servers
[71:40] can send large responses to the client
[71:43] first one is multiart request multiart
[71:46] is usually used for sending large files
[71:48] or any kind of files to the server from
[71:51] the client and the difference between
[71:53] our typical Json request body is in
[71:55] multiart request the file the data of
[71:59] the file the binary data is transferred
[72:01] to the server in Parts in different
[72:04] parts that's why it is called multiart
[72:06] request so let's see how it looks like I
[72:09] have selected a picture and let's click
[72:13] on upload
[72:15] file now let's look at the response of
[72:18] this here is what the request looks like
[72:20] it is a post request and we are
[72:23] specifying a Content length and our
[72:26] content type is multiart form data and
[72:30] this is the important part the boundary
[72:33] and why we need this is since our binary
[72:37] data the binary data of the file is
[72:40] transferred in parts we want to specify
[72:43] what is going to be the delimit what
[72:46] will separate the parts right we need
[72:48] some kind of code that will separate the
[72:50] parts so we are saying this will be our
[72:53] delimiter and if we do a search
[72:59] here we have the delimeter at the start
[73:02] of the binary data and the next
[73:04] occurrence
[73:05] is at the end of it when the all the
[73:09] binary data ends in the request body
[73:12] right that is the use of the boundary
[73:14] parameter and that is how we transfer a
[73:17] large file to the server and the server
[73:19] can read the file responds with the some
[73:22] details of the file in order to say that
[73:24] the upload was successful the idea is
[73:27] whenever we want to transfer large files
[73:29] to the server we should use multiart
[73:32] requests okay now the second thing is
[73:35] receiving large responses from the
[73:37] server for this demo I have used a large
[73:41] text file in the server side and we want
[73:44] to stream the data to the client side in
[73:47] chunks that's what we want to do so
[73:50] let's start the so let's start the
[73:53] request and see how it looks like
[73:55] click on stream
[73:57] data so as you can see this is the first
[74:03] chunk okay so if you go
[74:09] here you can see that we are receiving
[74:12] chunks continuously from the server in
[74:14] different different requests so the
[74:15] request is pretty much a normal request
[74:18] it is a get request let's look at the
[74:20] response what the response looks like
[74:22] these are the three important things
[74:24] that we have to to consider one is
[74:26] content type it is saying that it is not
[74:29] a text content right it is a text event
[74:31] stream which says it will stream the
[74:34] data to the client through different
[74:36] events and the second one is the
[74:38] connection keep alive it says keep the
[74:40] connection alive until all the data is
[74:42] sent and if is here we are still
[74:44] receiving the chunks and we can keep
[74:47] scrolling and scrolling and until the
[74:49] file is completely transferred the
[74:51] server will keep sending the data in
[74:53] chunks and how does it work because of
[74:56] these headers the content type text
[74:58] event stream and the connection keep
[75:00] live right and the client keeps
[75:03] appending all the data that it is
[75:05] receiving from the server and
[75:06] constructing this whole text file and
[75:10] that is how we transfer a large file
[75:13] from a server to the client using chunk
[75:16] transfer or text event stream and the
[75:18] last thing before we end this lesson I
[75:21] just want to give a brief idea about
[75:23] what these terms mean SSL or TLS or
[75:26] https even though we don't explicitly
[75:28] work with them it's good to know what
[75:30] are these SSL was the original protocol
[75:34] for securing Communications between
[75:36] client like a web browser and server it
[75:39] encrypts data so that the sensitive
[75:42] information like passwords or credit
[75:44] card numbers cannot be intercepted by
[75:46] attackers right it was the original
[75:48] encryption mechanism between clients and
[75:50] server now currently SSL is outdated due
[75:54] to some some security vulnerabilities
[75:56] and has been replaced by TLS so this is
[76:00] the modern version of the encryption
[76:02] that client and servers use for data
[76:04] transmission TLS is a modern and more
[76:07] secure version of SSL it encrypts data
[76:09] in transit ensuring that any data sent
[76:12] between the client and server is
[76:14] protected from interception and
[76:16] tampering how it works is TLS uses
[76:19] certificates to authenticate the server
[76:21] and establish an encrypted connection
[76:23] preventing Eve dropping and data bries
[76:26] TLS is continuously updated with newer
[76:28] versions offering better security the
[76:30] current recommended version is TLS 1.
[76:34] and what is https then https is
[76:37] basically HTTP but more secutive
[76:41] features which is which are provided by
[76:44] SSL or TLS initially it was SSL and now
[76:48] it is TLS the underlying mechanism is
[76:50] TLS and https is the one which uses TLS
[76:56] how it works is when you visit a website
[76:58] using
[76:59] https TLS encrypts the communication
[77:02] between your browser and the server this
[77:05] protects sensitive data like login
[77:07] credentials from being intercepted by
[77:09] the attackers and that much information
[77:11] is more than enough on this topic that's
[77:14] all you need to know about TLS and sdps
[77:16] to work on application Level great we
[77:20] talked about a lot of stuff I hope
[77:22] you're able to digest that and I hope
[77:25] you rewatch some of the sections so that
[77:28] you are able to internalize all of them
[77:30] and overally this is all you need to
[77:33] know about HTTP at least of course there
[77:37] are more stuff to read if you want on
[77:39] HTTP or TLS or PCP protocol different
[77:43] different components of HTTP but in
[77:45] order to work on backend systems if you
[77:48] understand this much if you internalize
[77:51] this much and you can visualize the
[77:53] whole flow of all the the components
[77:55] that we talked about today then you're
[77:57] good to go you'll be able to understand
[77:59] all you need to understand and you'll be
[78:01] able to debug most of the stuff now that
[78:03] you understand how the system works
[78:06] behind the scenes and what are the
[78:07] components that come into play in
[78:09] different different flows that's all
[78:11] about http