# Transcript — "8. Authentication and authorization for backend engineers"

Channel: Sriniously | Duration: 95:56 (5756s) | Uploaded: 2024-12-23 | URL: https://www.youtube.com/watch?v=A95rliroC8Q

Source: YouTube auto-generated captions (json3), lightly reformatted to `[m:ss] text` lines. This is raw ASR (automatic speech recognition) output — it is **not** corrected for grammar or word errors below. Known ASR substitutions to keep in mind while reading (do not treat these as the presenter's error, they are transcription artifacts):

- "jws" / "gwts" / "j wts" / "gilies" → **JWT(s)**
- "wor" / "au" / "oo" / "O" (standalone) → **OAuth**
- "arback" → **RBAC** (role-based access control)
- "karos" → **Kerberos**
- "oidc" → **OIDC** (OpenID Connect)
- "sttp" → **HTTP** (typo in ASR)
- "Whitfield Dey and Martin Helman" / "Diffy Helman" → **Whitfield Diffie and Martin Hellman** / **Diffie–Hellman**
- "mcast" / "mcash" → **Memcached**
- "ozero" / "au0" → **Auth0**
- "chat gbt" / "chaty" / "jat gbt" / "chity" → **ChatGPT**
- "goang" → **Golang**
- "ctss" → **CTSS** (Compatible Time-Sharing System)
- "pki" → **PKI** (Public Key Infrastructure)

Timestamps mark the start of each caption chunk (not sentence boundaries), per YouTube's json3 caption format.

---

[0:00] and finally my favorite topic which is
[0:03] authentication and authorization and
[0:06] this is probably one of those areas
[0:08] which we encounter every day I'm pretty
[0:10] sure all of us have used authentication
[0:13] screens before you have we have logged
[0:16] into different platforms you have signed
[0:17] up into different platforms those are
[0:19] basically called the authentication
[0:21] flows and to summarize everything in two
[0:24] sentences uh authentication can be
[0:27] explained as something a mechanism to
[0:30] assign an identity to a subject to say
[0:34] in the technical terms and basically to
[0:36] answer the question of who are you
[0:39] authentication basically means who are
[0:42] you in a given context in a given
[0:44] context the context can be a platform a
[0:48] operating system uh or your phone
[0:51] anything this the answer to this
[0:53] question the process of finding the
[0:55] answer to the this question is called
[0:58] authentication in the same way the
[1:00] answer to this question which is what
[1:02] can you do in that context in that
[1:05] platform in that operating system all
[1:07] your capabilities all your permissions
[1:10] to say in the technical jargon those
[1:12] things the process of finding the answer
[1:15] of the question what can you do in a
[1:19] particular context that process is
[1:22] called authorization those are the two
[1:25] sentence summaries of the whole topic
[1:29] and this is what we are going to talk
[1:31] about in this video and we'll dive into
[1:34] different aspects uh different
[1:36] components of authentication and
[1:37] authorization basically have a general
[1:41] high level and Technical understanding
[1:43] of how it works what is the importance
[1:46] what are the different things that make
[1:47] up and build the whole authentication
[1:50] and authorization flows and everything
[1:51] surrounding it now before we dive in
[1:54] let's have some historical context of
[1:56] authentication so first we're going to
[1:59] start with
[2:00] authentication right and for
[2:03] authentication let's have some
[2:05] historical context of what was the use
[2:07] of it how did we reach here and how did
[2:11] we reach to the modern methods of
[2:14] authentication so the story start
[2:16] somewhere in pre-industrial societies
[2:19] and here authentication was pretty
[2:23] intrinsic uh by that I mean it was
[2:27] implied so an identity of a person or a
[2:30] subject was the same as the subject's
[2:35] recognition and what that means is
[2:37] someone someone who is already respected
[2:39] in the community let's say a village
[2:42] Elder could vouch for a person and Deals
[2:46] whatever deals were made uh during those
[2:49] times were sealed with a handshake uh an
[2:51] act of symbolizing Mutual recognition
[2:54] and agreement even though it was pretty
[2:56] Elementary this method leveraged a form
[2:59] of auth authentication based on human
[3:01] contextual trust it was based on humans
[3:05] right it was based on trust and that's
[3:07] how people started the initial methods
[3:10] of
[3:11] authentication but as populations grew
[3:14] interactions extended Beyond uh familiar
[3:17] circles uh like Beyond this soci Beyond
[3:21] this Village implicit trust mechanisms
[3:24] fail to scale this cannot scale right
[3:26] because this person who is this whoever
[3:28] this is in the community the Elder
[3:30] Village Elder that guy is not trusted in
[3:33] all the communities in all over the
[3:35] society in different different countries
[3:36] or continents right this method cannot
[3:39] scale so this marked the beginning of
[3:42] his search for explicit authentication
[3:45] explicit o initially we said this was
[3:48] implicit o which is based on trust
[3:51] people needed proofs of identity that
[3:54] could function independently of personal
[3:57] acquaintance independently of any person
[4:00] and that led to that led to seals and
[4:05] cryptographic era so by the medieval
[4:09] period Society needed this is society
[4:13] Society needed a system that scaled
[4:15] Beyond personal recognition which we
[4:17] talked about earlier just based on
[4:19] people of trusted reputation who can
[4:22] vouch for other people or other subjects
[4:24] or other deals so Society needed a
[4:26] system which is which can scale beyond
[4:29] that and during those times people came
[4:32] up with this system which is called a
[4:34] seal it was Wax Seal people who have
[4:38] watched different movies or series of uh
[4:40] historical times you must have come
[4:43] across this this is like some seal and
[4:46] this was know attached to different
[4:48] letters or different agreements as a
[4:51] some form of authentication or you know
[4:53] some form of agreement and it was one
[4:56] form of early cryptographic mechanism a
[4:59] seal uh which was of a unique pattern
[5:02] and this is put on documents uh which
[5:05] acted as signatures today we have
[5:07] signature digital signatures and uh
[5:09] handwriting based signatures this was
[5:11] one kind of signature during the
[5:13] medieval period and these seals function
[5:15] as the first widely adopted
[5:18] authentication tokens you can say these
[5:20] were one kind of authentication tokens
[5:23] during those times and they were kind of
[5:27] a physical representations of identity
[5:29] that relied on possession something you
[5:32] have if you have this seal you have this
[5:34] in your possession then you are said to
[5:36] be authenticated and you can verify
[5:39] yourself using those seals seals had
[5:41] their vulnerabilities they were prone to
[5:43] forgery uh marking the first recorded
[5:45] instan of authentication bypass attacks
[5:48] so we have in the modern times different
[5:50] types of authentication attacks one of
[5:52] those kinds is a bypass attack a bypass
[5:55] attack basically means skipping the
[5:57] authentication with malicious intents
[5:59] forging these kinds of seals for
[6:02] malicious intents was one kind of bypass
[6:05] attacks during the medieval period and
[6:08] this led to the evolution of more
[6:10] sophisticated mechanisms uh including
[6:12] things like uh water marks and encrypted
[6:16] codes right used in different trade
[6:18] documentation setting a foundation for
[6:21] cryptographic thinking people started
[6:23] thinking more about codes how codes can
[6:26] evolve to prevent different kinds of
[6:29] attacks and forgeries and frauds and
[6:31] that led to the next era which was past
[6:36] phrases and shared secrets so we can say
[6:40] during the times of
[6:42] Industrial Revolution during the of
[6:45] Industrial Revolution a lot of progress
[6:48] happened in terms of machines right in
[6:51] terms of machines a lot of progress
[6:53] happened and the whole world started to
[6:55] change and at the same time at the same
[6:58] time communication
[7:00] systems also started to get upgrades
[7:03] Communications systems also started to
[7:05] progress they started to evolve into
[7:07] more secure and more advanced form of
[7:09] communications and during those times is
[7:12] technology called telegraph was
[7:15] introduced and Telegraph became a
[7:18] critical infrastructure and with it came
[7:21] the need for secure message validation
[7:24] and operators whoever was operating
[7:27] these telegraphs they used pre-agreed
[7:30] pass phrases you can say you can call it
[7:33] also password but there are some form of
[7:36] pass phrases and that was an early form
[7:39] of shared secrets and these pass phases
[7:43] were the same as static passwords like
[7:45] they are not dynamic they decided on one
[7:49] static string one static password and
[7:51] they used it as a pass among them and
[7:55] that relied on the principle of we can
[7:58] say
[8:00] something you know earlier the principle
[8:03] was something you possessed something
[8:07] you possessed which was a wax seal a
[8:10] some kind of token that you possessed
[8:12] that you can show to verify yourself and
[8:15] that got evolved into something you know
[8:18] which is which is much better in terms
[8:20] of security and that was one step into
[8:22] the evolution of which in the modern
[8:24] times you know as password that time it
[8:27] was called P phrases and that that the
[8:30] principle whole principle of
[8:31] authentication changed into something
[8:32] you know which is inside your brain or
[8:35] in some form of communication either
[8:37] written or verbal and after that we can
[8:40] say we can skip all that to the modern
[8:43] times of computation computation
[8:45] computational architecture and all the
[8:47] modern authentication that we know of
[8:49] and the first form of computation which
[8:52] you already know is main frames main
[8:55] frames in the somewhere in mid 20th
[8:58] century and and authentication entered
[9:01] its first digital phase so in there is a
[9:04] story called in
[9:06] 1961 researchers at mit's project Mac
[9:10] they were working with something called
[9:12] compatible time sharing systems also
[9:14] known as ctss and they introduced the
[9:17] concept of passwords for multi-user
[9:19] systems basically they were trying to
[9:21] come up with some kind of system which
[9:24] will allow multiple users to use a
[9:27] computer without Shar sharing the data
[9:31] without sharing a users data between
[9:33] each other between each other and what
[9:36] they did was they stored password in PL
[9:38] text which was in itself a very critical
[9:42] vulnerability and that came into view
[9:45] when one of them printed the password
[9:48] file in plain text because you can it
[9:50] was a plain text file you can print the
[9:52] password and that was the time when that
[9:54] vulnerability came into place and people
[9:57] got aware of that and this incident the
[10:00] printing of the password file this
[10:02] incident marked the Genesis of secure
[10:05] password storage mechanisms right now we
[10:07] have this philosophy that password
[10:09] should not be stored in plain text and
[10:12] this incident of someone printing the
[10:13] password file in a printer that was the
[10:16] initial idea that motivated people to
[10:19] the philosophy of storing passwords
[10:22] securely and that led to different
[10:25] Innovations like hashing that you use uh
[10:29] pretty pretty frequently today to store
[10:31] passwords in our databases and different
[10:34] cryptographic algorithms which
[10:36] transformed passwords into irreversible
[10:38] fixed length representations so hashing
[10:41] is basically cryptographically so you
[10:44] can say there is some kind of algorithm
[10:47] it does some kind of computation you
[10:49] provide it a plain text uh string provid
[10:52] it and in turn it returns you a hashed
[10:57] string a hash string basically means it
[11:00] has a computational algorithm it will
[11:03] transform that string the plain text
[11:05] into a fixed length the length won't
[11:09] change it does not matter you provided a
[11:11] three character string or a 100
[11:14] character string the length of the hash
[11:16] will stay the same depending on the
[11:17] hashing algorithm and it will provide
[11:20] you the same result for the same string
[11:22] every time that was the promise of the
[11:24] hashing algorithm so these kinds of
[11:27] algorithms started to emerge during in
[11:29] this era and authentication began to
[11:34] align with the principles of
[11:35] confidentiality integrity and
[11:37] availability the core tenets of
[11:39] information security and then in the
[11:42] 1970s an explosion in in cryptographic
[11:46] research driven by the work of great
[11:48] people like Whitfield Dey and Martin
[11:50] Helman the people who have come up with
[11:52] cryptographic algorithms their invention
[11:55] of the Diffy Helman key exchange
[11:58] introduced the concept of asymmetric
[12:01] asymmetric cryptography enabling two
[12:04] parties to establish a shared secret
[12:06] over a untrusted medium that was the
[12:09] first time asymmetric cryptographic
[12:12] technique asymmetric cryptography became
[12:14] the backbone of modern authentication
[12:16] protocols all the protocols that we have
[12:19] now those are all based on asymmetric
[12:21] key cryptography and you they are also
[12:25] called pki public Kee infrastructure
[12:28] systems and this era also gave the rise
[12:30] to protocols like karos which introduced
[12:33] ticket based authentication and karos
[12:36] relied on trusted third parties to issue
[12:38] tickets that verified both the user and
[12:40] service identity which is a precursor to
[12:43] token based authentication system that
[12:45] we have now and we will shortly look at
[12:48] those token based authentication methods
[12:50] right now we are just exploring how all
[12:53] the dots connect together how the
[12:54] historical context led to what we have
[12:57] today led to what we use used today all
[13:00] the different algorithms mechanisms
[13:02] methods and standard practices moving on
[13:05] if we go forward during around
[13:08] 1990s when the internet was growing a
[13:11] need for scalable scalable
[13:15] authentication methods was also Rising
[13:17] simple username and password based
[13:21] systems were not enough and they were
[13:24] not strong enough against brute force
[13:26] and dictionary attacks that are new
[13:29] newly coming during those times and that
[13:32] led to something called that we have MFA
[13:35] which is multiactor
[13:37] authentication so MFA came with the idea
[13:41] of a combination of different principles
[13:44] it combined let's say three things one
[13:46] thing is something you know with
[13:49] something you have with something you
[13:54] are basically something you know can be
[13:57] passwords or passwords or pins something
[14:00] you have can be cards smart cards or OTB
[14:04] generators right and something you are
[14:08] that is your personal identification it
[14:11] can be biometric data biometric data
[14:14] like fingerprints or retina scans right
[14:18] and MF came with this revolution of
[14:21] combining different principles different
[14:23] level layers of principles that provide
[14:25] a combined security to all kinds of
[14:29] authentication applications and because
[14:31] of that biometric authentication emerged
[14:34] as a groundbreaking development
[14:35] leveraging pattern recognition
[14:37] algorithms and statistical models to
[14:40] identify users based on unique physical
[14:43] traits however biometric systems
[14:46] introduce challenges of false positives
[14:48] negatives and uh template security so
[14:52] that is also not enough biometric
[14:54] security was not the on step solution
[14:56] for all the problems that were emerging
[14:59] during those times and after that you
[15:01] can say we are finally into the modern
[15:04] times modern times we can which we can
[15:07] Call 21st century the time that we live
[15:11] today and in the 21st century the rise
[15:14] of things like cloud computing and
[15:17] mobile devices and API based
[15:20] architectures they demanded Advanced
[15:23] authentication Frameworks none of the
[15:25] above authentication methods or
[15:27] Frameworks or principles were enough so
[15:30] we needed more advanced more technically
[15:32] robust implementations of authentication
[15:35] and during and because of those Demands
[15:37] a lot of different authentication
[15:40] components or authentication techniques
[15:43] emerged and among those we can say some
[15:46] of the important things are o o o 2
[15:52] these are the ones that we still use
[15:54] today and these are the most popular
[15:56] ones these are I'm just talking about
[15:57] the different comp components of
[15:59] authentication that we are going to
[16:01] discuss soon another thing is
[16:04] jwt's then we have zero trust
[16:08] architecture we also have for
[16:12] passwordless passwordless authentication
[16:15] system like uh web authentication
[16:17] eliminate passwords entirely relying on
[16:19] public key and private key stored in
[16:21] Hardware devices we'll discuss O2 n JWT
[16:25] shortly and then this and this is the
[16:29] time that we live now and this is what
[16:31] the future looks like as of now during
[16:34] the time I record this video we have a
[16:36] couple of candidates for the future of
[16:39] authentication world we have
[16:41] decentralized identity decentralized
[16:43] identity that that is created using
[16:46] popular Technologies like blockchain
[16:48] they they offer a they offer a lot of
[16:51] features robust features for
[16:53] authentication people are still they are
[16:55] still in early stages now and people are
[16:57] still experimenting they
[16:59] are promising and a potential candidate
[17:02] for future of authentication then the
[17:04] second is behavioral
[17:06] Biometrics we have this concept called
[17:09] post Quantum cryptography so post
[17:13] Quantum cryptography is basically the
[17:15] idea that once quantum computers start
[17:18] getting used heavily they are going to
[17:21] break all the cryptographic algorithms
[17:23] that we have now that provide the sense
[17:26] of security that we have that our data
[17:28] our passwords our sensitive data is
[17:31] secure because of these algorithms we
[17:33] have RSA and um different different
[17:36] types of public key private key
[17:38] algorithms that are very difficult to
[17:40] break with the hardware with the
[17:43] computation capability of systems that
[17:46] we possess today so once quantum
[17:49] computers get uh used heavily uh once
[17:52] they get common enough all these
[17:54] algorithms cryptographic algorithms they
[17:56] are going to break because quantum
[17:58] computers are very very very fast in
[18:01] terms of what you have today and these
[18:03] algorithms are not made for that this
[18:05] concept called post Quantum uh
[18:07] cryptography is basically cryptographic
[18:10] techniques that are even secure for
[18:11] quantum computers we already have some
[18:14] algorithms as of my knowledge and you
[18:16] can read up on that all in all this is
[18:19] pretty much all the historical context
[18:22] that we have of authentication in our
[18:24] knowledge with that let's move on to the
[18:27] technical part the interesting part that
[18:30] you as a backend engineer should have
[18:32] the knowledge of before I jump into
[18:34] authentication I want to introduce three
[18:37] components that we are going to discuss
[18:39] again and again uh in this whole video
[18:42] so I feel it's better to introduce them
[18:45] right now before we start anything so
[18:47] that you have some kind of context or
[18:49] some kind of familiarity when you hear
[18:50] them and these three are very important
[18:53] in all the authentication on
[18:54] authorization flows though they are
[18:56] sessions J WTS
[18:59] cookies and we'll discuss what are they
[19:01] let's start with sessions when the web
[19:04] started when the whole internet game
[19:07] started
[19:09] HTTP protocol that we have that we use
[19:13] for our client server communication if
[19:15] you have watched my HTTP video then
[19:17] you'll understand what I'm talking about
[19:19] HTTP emerged as the backbone of all the
[19:23] commun communications between client and
[19:25] servers and by Design by Design sttp was
[19:31] stateless stateless stateless which
[19:34] basically means HTTP treated every
[19:37] request as an isolated interaction so it
[19:40] did not remember what was what was your
[19:42] previous request every request had
[19:45] enough and all the information that the
[19:47] server needed to perform the business
[19:49] logic that's what it basically means for
[19:51] a stateless protocol it has it had or it
[19:54] has no memory of any past exchanges and
[19:58] this was enough and this was ideal even
[20:01] for the earlier web the web that we
[20:04] started with which mostly consisted of
[20:06] static Pages static images and data that
[20:10] people mostly read about just you look
[20:12] at a website you read something and you
[20:14] move on rable data static data that we
[20:18] can call and people did not need
[20:21] continuity people did not need memory
[20:24] between different requests that was not
[20:26] a need when it was designed
[20:29] however however when we evolved as the
[20:33] web transitioned into Dynamic content
[20:36] and it happened very soon and when it
[20:39] evolved into Dynamic content the
[20:41] statelessness statelessness of HTTP
[20:44] became a bottleneck how because we had
[20:47] different types of websites a highly
[20:49] interactive websites websites like
[20:51] e-commerce sites which need to remember
[20:53] what are the items in your cart that is
[20:56] one example of the interaction or How
[20:58] could a user remain logged in while
[21:01] navigating between different pages that
[21:03] was another uh need and these questions
[21:06] marked the beginning of stateful
[21:08] interactions in the web stateful
[21:11] interactions it was the need for
[21:13] stateful interactions otherwise modern
[21:15] websites modern needs of Technology was
[21:19] not uh met that's why we needed the web
[21:21] to be stateful which HTTP was not and
[21:26] that's why the concept of session came
[21:29] into play a session basically provided a
[21:32] way to establish temporary server side
[21:35] context for each user and it has some
[21:39] kind of memory about the user that the
[21:41] server can have to remember the user
[21:45] when the user makes a request next time
[21:47] so how did it work first part was
[21:50] session creation when a user logged in
[21:53] the server created a unique session ID
[21:56] and it stored it along alongside the
[21:59] relevant user data whatever the users's
[22:01] role name whatever the data the server
[22:03] needed uh to do different kinds of
[22:05] operation again and again it stored it
[22:08] with the session ID whatever the cart
[22:10] items of the user is all those
[22:12] information that the server needed
[22:14] repeatedly it stored it in a persistent
[22:17] store it can be a database or it can be
[22:20] a redis store which is a inmemory uh
[22:23] persistent store compared to database
[22:25] which is a file based persistent store
[22:27] so the server stored the session ID with
[22:30] all the user data the cart items or
[22:34] whether the user is authenticated or not
[22:36] all these different kinds of information
[22:38] with the session ID is stored in some
[22:39] kind of persistent store and the second
[22:42] phase
[22:43] is the session ID this key unique key
[22:47] was sent to the client which is a
[22:49] browser the server is somewhere in the
[22:51] remote it's it is somewhere in the cloud
[22:55] and the session ID is sent to the user
[22:57] which on a browser as a cookie we will
[23:00] see what a cookie is but it is sent to
[23:02] the user as a cookie and all the
[23:05] requests and all the requests that the
[23:07] client made after that after the session
[23:10] being created included that cookie with
[23:13] those requests so that the cookie can
[23:16] have the session ID and using this
[23:18] session ID server can fetch this
[23:21] information all the cart items users
[23:23] data from this persistent store it can
[23:25] be redes or itav so basically this
[23:27] session IDE enable the web to have some
[23:31] kind of memory enable the servers to
[23:33] have some kind of memory for the sake of
[23:35] the user for the sake of the client and
[23:38] in the third phase you can say these
[23:41] sessions were short lift which means
[23:44] they had an expired date so let's say if
[23:47] the session's expired date is 15 minutes
[23:50] so after 15 minutes the user sends this
[23:53] session ID to the server and they are
[23:54] expired so the server creates another
[23:56] session and sends the session ID stores
[23:58] the user data in the persistance store
[24:00] and that's how it works again and again
[24:03] that's how this whole session thing
[24:05] works and initially initially sessions
[24:09] started with file based sessions those
[24:12] were the early session implementations
[24:15] and that stored data in files on the
[24:18] server even though they were simple that
[24:20] approach suffered from scality issues as
[24:22] the number of users grew and server
[24:26] started to implements implement database
[24:29] packed sessions to handle large user
[24:31] bases and to make the server scalable
[24:34] sessions data moved to databases which
[24:36] provided faster lookups and persistent
[24:38] storage across server restarts that data
[24:41] stored in the databases and even though
[24:43] the server restarted the session became
[24:45] available the session stayed available
[24:47] to the server and eventually we remove
[24:52] we move to distributed architectures and
[24:56] during this era the session storage the
[24:59] persistent Store where the servers
[25:01] stored the sessions and the users
[25:02] information move to distributed storage
[25:05] distributed storage like that we have
[25:07] redis which is a inmemory store inmemory
[25:10] store basically means storing data in
[25:12] Ram compared to hard disk that's a on
[25:15] line explanation or mcast which is also
[25:19] another in memory store and servers
[25:21] started to use these these were
[25:23] comparatively faster as compared to DB
[25:25] lookups because they were in memory
[25:27] stores so that's how of the uh storage
[25:30] evolution of sessions happened and we
[25:32] still use sessions even today for the
[25:35] same purpose to provide some kind of
[25:38] memory to our servers moving on then we
[25:41] have is jws and this is a very popular
[25:46] technology in the current times these
[25:48] are very popular and we will see why
[25:51] they become popular what are the
[25:53] advantages that they offered as compared
[25:55] to our traditional session based uh
[25:58] authentication approach what are the
[26:00] additional benefits of using jts that
[26:03] cause their popularity so continuing our
[26:06] earlier session discussion by the mid
[26:09] 2000s by the mid 2000s web applications
[26:12] grown into globally distributed systems
[26:17] and stateful systems stateful systems
[26:20] even though they were effective they
[26:22] caused a bottle link because first thing
[26:27] memory maintaining session data for
[26:29] millions of users became costly so we
[26:33] right now we are talking about what led
[26:34] to the emergence of gilies so first
[26:37] thing is retaining session data for
[26:40] thousands and millions and billions of
[26:41] users became a large overhead for a lot
[26:44] of servers second thing is
[26:48] replication what this means is in
[26:50] distributed architectures synchronizing
[26:53] session data across servers or regions
[26:56] one server could be in one part of the
[26:58] World another server could be in the
[27:00] opposite part of the world so
[27:01] synchronizing the user data across these
[27:04] servers from different regions introduce
[27:07] latency so the authentication flow
[27:09] introduced latency which is basically
[27:12] means delays in authenticating the user
[27:14] and consistency challenges because of
[27:17] the synchronizing need and that led to
[27:21] the birth of
[27:22] gwts
[27:24] JWT because developers sought a solution
[27:28] that could offload state from the server
[27:30] while maintaining security and integrity
[27:33] that's what people came up with jws jws
[27:37] which were formalized in the
[27:39] 2015 were a stateless mechanism
[27:43] stateless this is the word to focus on
[27:46] stateless there is stateless mechanism
[27:49] for transferring claims we'll see what
[27:51] claims are shortly transferring claims
[27:54] in a stateless manner between different
[27:57] parties let's say two systems
[27:59] transfering claims in a stateless manner
[28:02] between two parties or two systems and
[28:05] the key Innovation here was
[28:07] selfcontained JWT s
[28:11] selfcontained tokens JWT tokens contain
[28:14] user data stuff like user ID their role
[28:17] and the cryptographic signatures in one
[28:20] token which are base 64 encoded if we go
[28:23] to the website called JWT doio
[28:28] we can take a look at what a JT looks
[28:30] like okay so this is what a JWT looks
[28:33] like this is the whole base 64 encoded
[28:36] JWT string and JWT has three parts so to
[28:41] get a high level idea we can look at the
[28:43] parts which are first part is the header
[28:46] the header basically specifies metadata
[28:49] metadata such as the signing algorithm
[28:53] which can help uh the server to get some
[28:57] information on what was the signing
[28:58] algorithm that is used while the J was
[29:01] being created so the first part the
[29:03] header basically contains metadata about
[29:06] the JWT itself stuff like the signing
[29:08] algorithm and the second part which is
[29:11] the payload data the data of the user
[29:14] the data that we store in the JWT the
[29:16] data that we actually need this also has
[29:19] some kind of format that we typically
[29:21] follow so the first thing is Sub sub is
[29:26] the field where we usually store the
[29:28] users ID we store the user ID and the
[29:31] user ID can be in any context it can be
[29:34] user ID uh from your database it can be
[29:37] user ID from an au provider it can be
[29:39] any user ID from any context this is
[29:42] just a storage mechanism right you store
[29:44] the user ID of the user in the sub field
[29:47] in the IAT field this stores when the
[29:50] JWT was issued that is the information
[29:53] the I field stores which means basically
[29:56] means issued at that's the full form of
[29:58] IAT and then we have optional Fields you
[30:01] can store the name of the user and the
[30:03] role of the user whether the user is an
[30:05] admin is a member or it is a role of
[30:08] editor or a viewer or writer whatever
[30:10] the role is you can store information
[30:12] like like that different kinds of
[30:14] information in different kinds of fields
[30:16] inside the payload this is the part
[30:19] where you can store information and the
[30:21] last part is the signature of the JWT to
[30:24] verify that whether you are the one who
[30:26] issued it whether this data has been
[30:28] tampered or not right and you can do
[30:31] that with a secret key that you can
[30:33] generate and keepy for yourself only you
[30:36] have an access to it if someone makes
[30:37] any change to the JWT and you verify
[30:41] that JWT with your secret key then the
[30:43] validation will fail because someone
[30:45] made some changes to the JWT and it is
[30:48] not tamper proof anymore and now you
[30:51] know that so that is not a JWT valid JWT
[30:54] anymore that's how you can verify users
[30:57] data in in a stateless manner now you
[31:00] don't have to store the session
[31:01] information anymore whole session
[31:03] verification mechanism just became
[31:06] stateless it it happens with every
[31:08] request it is very lightweight and saves
[31:10] a lot of storage cost so these are the
[31:12] advantages that jws offered that made a
[31:16] lot of things in the authentication
[31:17] workflows very simple the first thing
[31:19] was
[31:20] statelessness which basically enabled no
[31:24] server side storage costs second thing
[31:27] was scalability
[31:28] scalability scalability basically means
[31:31] a lot of servers these days use the
[31:33] microservice architecture and
[31:35] distributed architecture and which means
[31:38] a cookie issued from one server cannot
[31:40] be used for a server which is in another
[31:43] domain as a in a microservice
[31:45] architecture so using technology such as
[31:49] JWT enabled a client to send the JWT to
[31:52] different different servers and all the
[31:54] servers will have the secret key of the
[31:57] JWT using which they can decode the jwd
[32:00] and verify the users's identity for now
[32:04] a lot of servers a server can be scaled
[32:06] to a lot of instances and they won't
[32:09] have to worry about user authentication
[32:12] anymore all the servers can do the user
[32:14] authentication at the same time using a
[32:16] shared secret key and that was one of
[32:19] the major benefits of gwts which and the
[32:22] third thing is the portability and
[32:25] because because of the lightweight
[32:27] nature because of the URL friendly
[32:28] nature because of the base 64 encoding
[32:30] string format jwt's could be passed
[32:33] between different systems they could be
[32:36] stored in local storage even though you
[32:37] should not do that they should they
[32:39] could be stored in cookies and a lot of
[32:42] different Limited Space storage systems
[32:45] they're very portable you can send them
[32:46] in url values and a lot of other
[32:49] advantages that JWT is offered in terms
[32:51] of portability and on top of that they
[32:54] also introduced some challenges One
[32:57] Challenge was token the the of token
[33:01] since JWT was stateless it was stateless
[33:04] there was no stored mechanism that the
[33:07] server used to uh validate the user's
[33:10] identity if someone has access to your
[33:14] JWT now they can impersonate as you they
[33:17] can use your JWT to perform actions on
[33:21] behalf of you that is the one
[33:23] disadvantage of gwts and there is no
[33:26] mechanism from the side to invalidate
[33:29] that token until it expired manually
[33:33] unless unless the server changed its
[33:37] secret the secret using which the server
[33:40] verified all the users now the problem
[33:44] with that is if the server changes the
[33:46] secret to invalidate one token now all
[33:49] the users of that platform of that
[33:52] system will have to login again and get
[33:55] new jws just because the server wanted
[33:57] to in validate token of one user that
[34:00] was one thing second thing was
[34:03] revocation so for some reason if the
[34:05] server wanted to to revoke some users
[34:08] access or some users uh access to the
[34:11] platform or access uh in different
[34:13] systems the server could not do that
[34:15] because jws since they are stateless you
[34:19] have no way to track the status of a JWT
[34:22] token until they are expired you cannot
[34:24] really do anything so these are the two
[34:26] major dis advantages that came up
[34:30] because of jts because of the use of jws
[34:33] even though these days we found some
[34:36] kind of solution for that for example
[34:38] for the first thing and the second thing
[34:40] together we use a hybrid approach of
[34:43] using gwts so using a hybrid approach
[34:46] again raises some questions first I'll
[34:49] tell you what a hybrid approach is which
[34:51] he came up with to beat the above two
[34:53] advantages so this is how it works the
[34:57] user logs in and the server sends it a
[35:00] token a JWT token which the user stores
[35:03] in its system okay and with every
[35:05] subsequent request to the server the
[35:07] user sends a JWT in either a
[35:09] authorization header or in any other
[35:12] form or a quicky or anything okay and
[35:15] that's how the server gets the JWT it
[35:17] verifies the JWT with its secret key and
[35:21] make sure the user has proper uh access
[35:23] or it can identify the user that's how
[35:26] it works in a JW
[35:28] based workflow so in the hybrid approach
[35:31] what we do is we combine statelessness
[35:34] with statefulness what that means is in
[35:37] a jwd typical workflow we don't make an
[35:40] additional lookup in our storage the
[35:44] storage could be a database lookup or a
[35:46] inmemory lookup like redis or mcash we
[35:49] don't do that we verify the JWT with a
[35:52] secret key and we find out who the user
[35:55] is using the user ID that is stored
[35:57] inside the J WT that's it we don't do
[36:00] any additional storage lookup now in the
[36:03] hybrid approach what happens after you
[36:05] verify the gwts after you uh have the
[36:09] verification step passed you maintain a
[36:12] blacklist of gwts in your persistance
[36:15] storage again it could be a database
[36:17] call or a inmemory call for redis or
[36:20] mcast and using that you can temporarily
[36:23] block some users revoke access for some
[36:26] users uh in case of some users account
[36:30] being hacked or some user doing some
[36:33] malicious activity you can temporarily
[36:36] block their access using a blacklist now
[36:39] the question it raises is the whole
[36:42] point of using JWT was the statelessness
[36:45] and if you are doing a persistent
[36:47] storage lookup for checking the validity
[36:49] of the jwd why not do the statefulness
[36:52] why not do the stateful approach in the
[36:55] first place which can provide this
[36:57] advantage and it is considered more
[37:00] secure so these are the kinds of
[37:03] questions that we frequently see uh in
[37:06] the industry typically the advice is
[37:08] don't think about all these different
[37:10] authentication strategies and all go
[37:12] with a Au provider we have a lot of
[37:15] different different types of
[37:17] authentication providers we have ozero
[37:19] we have the modern Alternatives like
[37:22] Clerk and all that's their headache
[37:24] that's their headache to worry about
[37:25] what technologies what components of
[37:28] authentication to use which is more
[37:30] secure which is a more secure way which
[37:32] are more secure techniques and
[37:33] everything the starting from the
[37:35] algorithm to Hash to salt all the
[37:38] different parts all the different
[37:39] headaches of authentication which which
[37:41] creates a secure authentication system
[37:44] that's their headache it's very
[37:45] important if you are building a medium
[37:48] to a largly complex system it's a good
[37:52] idea to go with an external o provider
[37:55] even though it's it's a good idea if
[37:56] you're learning backend engineering to
[37:58] implement your own o understand how the
[38:00] different parts work and understand the
[38:03] tradeoffs understand the advantages and
[38:06] disadvantages everything after that in a
[38:09] production system go with au provider go
[38:12] with an O provider unless you're very
[38:14] confident about your authentication
[38:16] workflows okay that is my two sents
[38:18] about what you should do with all this
[38:20] confusion about what is right what is
[38:22] not and all and the third thing that we
[38:24] have is Cookie and we have already
[38:26] discussed and talked about using cookies
[38:29] in in the earlier two examples for
[38:31] example in the session based
[38:33] authentication uh first I'll explain
[38:35] what a cookie is Cookie is basically
[38:37] some way of storing a piece of
[38:41] information it can be any string any
[38:44] value it is one way of storing this
[38:46] information in a user's browser from the
[38:48] server side that is the important part
[38:51] using cookies using cookies servers now
[38:55] can store some information in client
[38:58] browsers from this side so this is a
[39:00] very nice features uh offered by
[39:02] browsers so using the HTTP request
[39:05] workflow a servers can store some kind
[39:08] of information in the users browser
[39:10] given given certain conditions
[39:13] conditions that that cookie is only
[39:16] accessible to that server a server
[39:18] cannot see other servers cookies so that
[39:21] is a nice feature that is a nice
[39:22] security feature offered by the browsers
[39:25] so using this whole mechanism cookies
[39:27] and all a cookie set by one server in a
[39:31] client's browser will be sent in all the
[39:34] subsequent request to that server so
[39:37] this whole Workplay of cookies the
[39:40] server storing the cookie in the users
[39:41] browser and the cookie being sent to the
[39:43] server with every subsequent request
[39:45] from the users browser this whole
[39:47] Workplay enables that during the
[39:51] authentication workflow so let's come
[39:54] here during the authentication workflow
[39:55] first a user a client authenticates with
[39:59] username and password to the server to
[40:02] the server and if the authentication is
[40:04] successful the server sets a cookie we
[40:07] can say a cookie with the authorization
[40:09] token this looks something like V A JWT
[40:12] token or a session ID it can be whatever
[40:14] depends on the implementation it stores
[40:16] it in the client's cookies and in
[40:19] subsequent request the client's browser
[40:22] it can be Chrome Firefox Papa whatever
[40:24] it is tends this information this cookie
[40:27] key to the server so that the server can
[40:30] validate authenticity of the token and
[40:33] it can authorize it can it can identify
[40:36] the user and it can authorize the user
[40:38] and do all the uh workflows that comes
[40:40] after the authentication so cookie is a
[40:43] very nice way to automate the process of
[40:45] server uh sending the token to the
[40:46] client and the client sending the token
[40:49] back to the server with every subsequent
[40:50] request all of this can be done from the
[40:53] server side using the mechanism called
[40:55] cookies because the server has access
[40:57] access to client cookies that is stored
[40:59] in the browser from the server side that
[41:01] is the part to focus on and that was
[41:03] about three major components of modern
[41:06] authentication now let's move on to
[41:10] different types of authentication types
[41:13] we pretty much already have discussed
[41:15] what are the two major types of
[41:17] authentication but here we can keep that
[41:19] as a topic at hand and discuss them at a
[41:22] very high level the first part
[41:24] is stateful authentication and the
[41:27] second is stateless we have also other
[41:30] methods of authentication we have API
[41:34] key based authentication we also have o
[41:38] 2.0 based authentication and these are
[41:42] pretty much all the major types of
[41:44] authentication that I can think of that
[41:46] we use as backend engineers in our
[41:49] day-to-day lives okay let's dive into
[41:51] each of these types and see how they
[41:53] work and what are the advantages
[41:56] disadvantages
[41:57] and when should you use which one and
[42:01] everything about them pretty much okay
[42:03] let's get into stateful authentication
[42:05] first one is a stateful okay all in all
[42:10] this is what stateful authentication
[42:12] typically looks like okay we have client
[42:16] here it is a browser let's say it is a
[42:19] browser it's a chrome we have the client
[42:21] here client and we have the server here
[42:25] okay first step
[42:27] during authentication the client sends
[42:31] username and password to the server
[42:33] username or password or email or
[42:35] password whatever the authentication
[42:36] mechanism is to the server the server
[42:39] checks the validity and the correctness
[42:42] of the password and the username on the
[42:44] email and all if they are correct if the
[42:46] user is eligible to authenticate into
[42:49] the platform the server generates a
[42:52] session ID we have talked about sessions
[42:54] already and this workflow also already
[42:56] but let's just discuss it again a
[42:59] session ID and the users data whatever
[43:02] it is and bundle s user data bundles
[43:05] them and stores in redis it can be a
[43:08] database also but mostly platforms use
[43:10] redis because of the fast read time Fast
[43:13] Access time of the redis as compared to
[43:15] our traditional databases okay and it
[43:17] stores in the redis and it sends the
[43:20] session ID back to the client back to
[43:23] the client in a cookie in a cookie
[43:27] stores it inside a cookie a HTTP only
[43:30] cookie which means JavaScript cannot
[43:32] access the cookie JavaScript cannot
[43:34] access the value of the session ID and
[43:37] the server sends the session ID to the
[43:39] client back in a cookie and because of
[43:43] the nature of the cookie because of the
[43:44] nature of the subsequent request
[43:46] attachment quality of the cookie what
[43:49] happens is all the request that happen
[43:52] after that one will have this cookie
[43:56] where where the session ID is present
[43:59] and the server will get this cookie the
[44:01] server will take that session ID and it
[44:03] will check the existence of that session
[44:06] ID in redis the expiry of that and the
[44:09] user data and everything and it can
[44:12] identify the user it can authorize the
[44:13] user or whatever it wants to do and the
[44:16] user can has the ability to call the API
[44:18] that's how the typical stateful
[44:20] authentication workflow works and the
[44:24] session ID can be any cryptographic
[44:27] random string it can be JWT token
[44:30] whatever it depends on the
[44:31] implementation and that's all about
[44:33] stateful authentication moving on to
[44:35] stateless authentication that's
[44:38] stateless and this is how stateless
[44:40] authentication works we have a client
[44:42] again we it's a browser and we have a
[44:46] server the user sends the username or
[44:48] password the email and password and
[44:51] password in the first request while the
[44:53] user is trying to login the server
[44:55] checks the authenticity of the username
[44:58] and password and if they are correct if
[45:00] they are correct the server generates a
[45:04] signed JWT token sign JWT token with a
[45:08] secret key the server has its own secret
[45:11] key using which it can sign gwts and it
[45:14] can verify gwts this is very important
[45:17] it has to be stored somewhere securely
[45:19] so that it can sign or verify jws and
[45:23] the server creates a new JW token which
[45:26] has the users information things like
[45:29] user ID user role Etc and it sends the
[45:33] JWT back to the client okay then in all
[45:37] the next requests if the client wants to
[45:40] identify itself it wants to authorize
[45:43] itself what it can do is it can send the
[45:45] JWT back in a header you can send in any
[45:49] way but the standard is you can send in
[45:52] a header called
[45:53] authorization and you paste the jwd here
[45:57] and you send it to the server the server
[46:00] extracts this token and it tries to
[46:02] verify it using the secret key that it
[46:06] has and it verifies it and then it can
[46:09] find out the user's ID and if the
[46:12] verification is successful the
[46:13] authentication is successful and the
[46:15] user can uh have a successful API
[46:17] response otherwise the Ser will throw an
[46:20] error called unauthorized or forbidden
[46:22] or whatever the convention is and that's
[46:24] how a stateless Authentication works
[46:27] because because it's called stateless
[46:29] because in a stateful authentication we
[46:31] need to look up a persistent store it
[46:33] can be a database or it can be red and
[46:37] in a stateless authentication whatever
[46:39] information that we need about the user
[46:41] is stored in the token itself in the JWT
[46:45] token itself which is a signed token
[46:48] which is a signed token and to verify
[46:51] the authenticity of the token we have a
[46:53] secret key so it's a self sustainable
[46:56] self containing token which has the
[46:58] users information that's why it's called
[47:00] a stateless token or a stateless method
[47:03] of authentication now when should you
[47:07] choose which one so to answer that you
[47:09] have to understand the pros and cons of
[47:11] both the different uh kinds of
[47:14] authentication mechanisms in a stateful
[47:17] authentication system the pros are you
[47:20] have the pros
[47:22] are first you have centralized control
[47:25] you have centralized control control
[47:27] over all the sessions you have real time
[47:29] information of all the active sessions
[47:31] of your users right because you have a
[47:33] persistent store to verify to get that
[47:36] kind of information and using that you
[47:38] can easily revoke access of a user you
[47:40] can revoke a session you can log out a
[47:43] user because you have the session you
[47:44] have the control in your hands and it is
[47:47] well suited for applications with modern
[47:49] traffic and strict session requirements
[47:51] and in my opinion most applications
[47:54] should go with a stateful authentication
[47:56] because because of the secure nature and
[47:59] the convenience of revoking tokens and
[48:01] revoking access of users and having
[48:03] real-time information about all the
[48:04] users access and the challenges of a
[48:07] stateful authentication is of course uh
[48:09] The Limited scalability issues and the
[48:14] higher operational complexity with
[48:16] distributed systems when you have
[48:17] multiple servers in multiple regions and
[48:19] all you have latency issues and all so
[48:22] those are some of the challenges of
[48:24] State full authentication in large
[48:27] systems in the same way a stateless
[48:30] authentication has Pros the cons of
[48:33] stateful authentication are the pros of
[48:35] stateless authentication the pros like
[48:38] scalability and no session store
[48:41] dependency and it's ideal for
[48:43] distributed architectures and mobile
[48:45] friendly applications where cookies are
[48:47] not a thing and all those cons of
[48:50] stateful authentication are the pros of
[48:53] stateless authentication but the cons
[48:55] are here is token revocation is complex
[48:59] and that is one major issue that once
[49:03] you issue a jwd token until it expires
[49:06] you have no way of uh revoking access of
[49:08] that user um and it could be due to
[49:12] various reasons because the user account
[49:14] might get compromised and the user
[49:16] contacted you using your support
[49:18] channels that the user wants to revoke
[49:20] that session the user wants to uh stop
[49:24] access to their account so so you don't
[49:27] have any way of doing that apart from
[49:30] changing your secret key of the JWT
[49:32] which will make all the users of your
[49:34] platform to log out which is a serious
[49:37] inconvenience so what can you do in this
[49:40] Cas is you can device a devise a hybrid
[49:44] approach where the main web app the main
[49:48] web app which runs in a browser you can
[49:51] choose stateful authentication for those
[49:53] clients you can have a hybrid approach
[49:56] where you authenticate your browsers
[49:58] your web apps using a stateful nature
[50:01] and the servers uh and the clients that
[50:04] use your apis in mobile apps where uh
[50:09] mobile apps or third party Integrations
[50:11] between different servers they can adopt
[50:13] a stat stateless authentication for
[50:15] scalability and simplicity so you can
[50:19] have a hybrid approach like this to beat
[50:21] the cons of both the authentication
[50:24] methods and now the third type of
[50:26] authentication method that we can
[50:28] discuss is API key based API key based
[50:31] authentication K us to a completely
[50:34] different set of use cases as compared
[50:36] to the stateful and stateless
[50:38] authentication so the primary reason
[50:41] people came up with API key based
[50:43] authentication and before we get into
[50:45] that let me explain how it works so this
[50:47] is how it works uh you go to a platform
[50:50] and you have access to the platform and
[50:52] you in the UI what you do is you go and
[50:56] click on generate an API keyy okay you
[50:59] can generate an API key uh then you will
[51:01] get an cryptographically random string
[51:04] uh cryptographically safe random string
[51:06] some some some string and you can use
[51:09] that string to gain access to the server
[51:13] which caters to this UI okay this server
[51:17] which is responsible for this UI now you
[51:19] can directly gain access to this server
[51:22] using this API key this is primarily why
[51:26] people with the concept of API keys so
[51:28] to give you one example everyone is
[51:31] familiar with the interface of chat gbt
[51:33] right so in chat gbt you can open and
[51:36] you can type something in the search bar
[51:38] and you'll get an response you'll get a
[51:40] response that is the UI okay that is the
[51:42] UI that we interact with but to cater to
[51:47] that UI there is somewhere in in the
[51:49] cloud not one server there are a lot of
[51:51] servers those are the servers that are
[51:54] responsible to send the response
[51:57] back to the client and the client
[51:59] renders that text in your UI in a very
[52:03] nice userfriendly way so that you can
[52:05] read and you get what you are looking
[52:08] for that's how the typical interaction
[52:09] works but open AI the company that
[52:13] created chat GPT they also have feature
[52:17] called API keys keys and why do people
[52:21] use that so that people who don't want
[52:25] to use chat gbt people who have
[52:27] different use cases of the the model the
[52:30] llm model uh that powers chat gbd it can
[52:34] be any model GPT 4 GPT 3.5 and all they
[52:38] want programmatic access to the server
[52:42] they want to let's say they might want
[52:45] to create a different UI for their use
[52:47] case and they want the servers response
[52:50] the chity server response in that UI how
[52:52] can they do that or they want the
[52:55] service response the response of jat gbt
[52:58] programmatically in their server they
[53:00] don't want their UI they are building
[53:02] some server they want the response of
[53:05] open AI uh chat GB and different models
[53:08] in the server programmatically okay not
[53:11] in terms of UI they need access in terms
[53:14] of programs for these kinds of use cases
[53:17] to provide access to your server not
[53:20] your UI not your platform to provide
[53:22] access to your server to a different set
[53:24] of users in a confined manner in a
[53:29] permission based manner in a expiry
[53:31] based manner to provide that kind of
[53:34] access people have come up with API keys
[53:37] so that I can use this key whatever key
[53:40] that has been generated with some set of
[53:43] permissions some set of expiry dates I
[53:45] can use this key and I can attach this
[53:48] key in some way in headers or depending
[53:51] on the server's implementation I can
[53:53] send this key back to the charity server
[53:56] whatever ever the server that has
[53:57] provided me with this key and I can do
[53:59] all the operations that the servers
[54:01] native platform can do I can also do
[54:03] using the apis okay I can get the access
[54:06] to the server using the API key that's
[54:09] the primary use case of API keys and
[54:12] people have come up with it for
[54:14] different different advantages first
[54:15] thing is uh they are easy to generate
[54:18] easy to generate you just go to the UI
[54:20] you click on generate and that's it you
[54:23] get an API key and you can use that API
[54:25] key to grammatically access the server
[54:28] second thing they are ideal for machine
[54:31] to machine communication what machine to
[54:33] machine communication means is what we
[54:36] generally see or what we generally use
[54:38] is client to machine communication what
[54:40] you can say client to server
[54:41] communication here we have a UI we
[54:43] interact with our Mouse we interact with
[54:45] our keyboard we interact visually with
[54:48] the server right with the UI and the UI
[54:51] sends programmatic requests to the
[54:53] server and the server does the business
[54:55] logic and sends a response back and the
[54:56] user renders those information renders
[55:00] those responses so that we can
[55:02] understand and we can again uh interact
[55:04] with it that's how the interaction works
[55:05] it's visual interaction it's client uh
[55:08] it's it's human interaction there is
[55:10] another kind of interaction which is
[55:12] called machine to machine interaction
[55:13] machine to machine interaction so let's
[55:15] say I have a server okay I have a server
[55:19] which to which I have a UI here for my
[55:23] platform and this is the server for my
[55:25] platform and this server
[55:26] wants to use the chat gpts capabilities
[55:29] so let's say in my UI the user types
[55:33] something some string and the US send a
[55:36] request to my server and says summarize
[55:38] this for me summarize this paragraph for
[55:41] me what I want to do I want to use the
[55:43] existing capabilities of chat GPD server
[55:46] so that I can summarize that paragraph
[55:49] and send it back to the user now this is
[55:52] called a machine to machine
[55:54] communication because my server visual
[55:57] machine there is no UI here there is no
[55:58] human interaction here everything is
[56:00] done programmatically I have written
[56:01] code here in whatever programming
[56:03] languages and that's how the server is
[56:05] running so This Server uses the API key
[56:08] that I have generated using chat gbt's
[56:11] platform uh interface my server using
[56:14] this API key to make a request to the
[56:16] chat JD server and it identifies uh my
[56:20] identity it it authorizes myself the my
[56:23] identity whatever plan I have whatever
[56:26] uh
[56:26] quot I have remaining whatever access I
[56:28] have using this API all this information
[56:31] is maintained in the server site chat GT
[56:33] server and they can identify they can
[56:35] find out that those information using
[56:37] the API key okay and I can use this key
[56:42] and I can get response from the chaty
[56:44] server and I can send the response back
[56:46] to my UI so this is how a machine to
[56:49] machine interaction looks like I can use
[56:51] my server to make request to other
[56:53] servers and get that response so it is
[56:55] different from like visual interaction
[56:58] or human interaction or uh UI to machine
[57:00] interaction API keys are ideal for these
[57:03] kinds of interactions because if because
[57:05] if you imagine in a typical in our
[57:08] stateful or stateless uh based
[57:10] authentication methods we need visual
[57:13] triggers we need human triggers because
[57:15] there is a login form where we manually
[57:18] have to type it out the username and
[57:20] password after to send this request
[57:22] there is uh some server validation
[57:23] happens and the server sends back a GWT
[57:25] token and you have to save that suar and
[57:27] all these complex interactions require
[57:29] some kind of human interference and
[57:31] that's why they are called client to
[57:34] servey interaction and in the machine to
[57:36] machine interaction the a simple
[57:38] workflow is you provide the machine a
[57:40] secret key it saves that in whatever
[57:43] environment variable or some kind of
[57:44] Secure Storage and it sends that in all
[57:47] the requests to identify itself instead
[57:49] of doing all the username password token
[57:51] and all those workflows and API keys are
[57:54] ideal for those kinds of interactions
[57:57] for programmatic interactions or machine
[57:59] to machine interactions now let's get
[58:01] into our last major type of
[58:04] authentication which is O 2.0 or open ID
[58:08] connect whatever it is called okay why
[58:13] do we need this why did we come up with
[58:15] it and everything surrounding it up
[58:17] until now up until now we have discussed
[58:19] different types of authentic State pull
[58:21] and stateless and API keys and all we
[58:24] have a very simple setup right right we
[58:27] create an account with uh username and
[58:29] password and every time you have to
[58:31] provide that authenticate yourself and
[58:33] you get a token and you return all and
[58:35] that's how the whole workflow works and
[58:38] the more platforms you visit the more
[58:41] sites you visit in your computer in your
[58:44] system the more credentials you create
[58:47] the more credentials you have to
[58:48] remember or the more credentials you
[58:50] have to maintain if you use a password
[58:52] manager this approach became a little
[58:55] problematic why first thing is security
[58:57] risk reusing password was very common uh
[59:01] during the initial era now I hope people
[59:04] have become more aware of this and they
[59:06] use uh automatic password generators and
[59:09] password managers to maintain their
[59:11] passwords but during the initial
[59:13] internet era reusing passwords like 1 2
[59:15] 3 4 5 or the string password was very
[59:18] common and a single breach compromised a
[59:21] lot of accounts the first thing with
[59:24] this password based approach was Secure
[59:26] risks reusing the same kind of passwords
[59:28] in multiple platforms or multiple
[59:31] websites the second thing is
[59:34] fatigue all this huge number of accounts
[59:37] to manage was very overwhelming for a
[59:40] single user and that gave rise to what
[59:43] we call it's a very important Concept in
[59:45] oath is called delegation Del sorry
[59:51] delegation what delegation means is we
[59:54] quickly came to a class of problem a
[59:58] problem for example
[60:01] websites one website started needing
[60:04] access to other websites resources for
[60:08] example a travel app a travel app like
[60:12] uh a hotel booking or a train booking
[60:15] app it needed access to access to Gmail
[60:19] your Gmail account to scan your flight
[60:23] tickets to programmatically scan your
[60:26] flight tickets that is one example of
[60:28] one platform one website needing access
[60:30] to resource of other platform the same
[60:32] way a social media app it can be
[60:35] anything Facebook or Twitter or anything
[60:38] there social media app that wants to
[60:41] import contacts contacts from other
[60:45] platform it it can be another social
[60:47] media platform or it can be your Google
[60:50] contacts anything right it wants to
[60:53] import Resource One platform wants to
[60:57] import resource from another platform
[61:00] programmatically see now you see the
[61:02] pattern this was a problem that this was
[61:05] a use case that we started to see uh
[61:08] which eventually uh gave rise to W so
[61:12] initially what happened was the initial
[61:15] solution that people came up with this
[61:17] issue of how one platform or one website
[61:20] can get get access to resources of
[61:23] another platform this is how you just
[61:25] use users came up with the solution they
[61:28] what they did was they shared passwords
[61:31] they started sharing passwords and this
[61:33] was disastrous this led to so many
[61:37] disasters because sharing a password
[61:40] meant giving full access giving access
[61:43] to everything in your account everything
[61:46] in your system and there is no way to
[61:49] limit permissions and the second thing
[61:52] was it was impossible to re roke access
[61:56] it is impossible to revoke access
[61:58] without changing your password
[62:00] everywhere since users used passwords
[62:03] same passwords everywhere and providing
[62:06] your password to one platform so that
[62:08] that platform can access the resource of
[62:11] another platform meant if you wanted to
[62:14] revoke the access permanently from your
[62:16] side you have to change your password
[62:18] not just in this side you have to change
[62:20] your password from all sides because now
[62:22] one platform has access to your password
[62:25] and it can do anything it wants which is
[62:27] a huge security issue that came up with
[62:31] this solution of sharing passwords for
[62:33] giving platforms access to resources of
[62:35] another platform okay that was the
[62:37] solution people came up with initially
[62:39] right now we have a problem that we
[62:43] called delegation problem a delegation
[62:46] problem which basically means providing
[62:49] access of one platform to another
[62:52] platform providing resources of one
[62:54] platform to another platform
[62:55] programmatically by a user and that was
[62:59] the time in 2007 the birth of O happened
[63:04] which basically meant open
[63:08] authorization and it was not just a
[63:11] protocol it was a very revolutionary
[63:13] idea it it it it made so many things
[63:16] easier so many things easier in our
[63:18] programming world that we have now so
[63:22] historically what happened was a couple
[63:25] of engineer
[63:26] a couple of Engineers from companies
[63:28] like Google or Twitter started working
[63:31] on standardizing a way so that users can
[63:35] access user can share access from one
[63:37] platform to another platform which is
[63:39] the delegation problem and what they did
[63:41] was they were trying to find a way to do
[63:45] that without sharing passwords which was
[63:48] a huge security risk so they came up
[63:51] with a technique of sharing
[63:54] tokens sharing tokens to share access
[63:58] the idea was this token has specific
[64:01] permission so a password has all the
[64:03] access to your user account while a
[64:06] token has specific access to a specific
[64:09] part of your account for example if you
[64:12] share your Google password with me I can
[64:15] I can I have access to everything I can
[64:18] view your Google photos I can see your
[64:21] Google Maps history and I can look at
[64:23] all your contacts and I can um see your
[64:25] your calendar I can add to your calendar
[64:27] I can remove everything I delete
[64:28] everything I can do everything I I can I
[64:31] want using that password but let's say
[64:33] if you share a token and that token only
[64:37] has capability to read my contacts okay
[64:41] not delete my contacts not add to my
[64:43] cont Del my contacts now I have
[64:46] permission for a specific part of a
[64:49] specific platform that you access that
[64:52] you have that I can access now I can
[64:54] read your Google cont tax so that was
[64:56] the idea that they came up with sharing
[64:59] tokens instead of passwords so there are
[65:02] different components uh of the technique
[65:04] that they came up with first was the
[65:06] resource owner the second was the client
[65:10] third was resource server and the fourth
[65:15] was authorization server and first thing
[65:19] who is the resource owner the user who
[65:21] owns the data so in this case let's say
[65:24] it's you you are the resource owner who
[65:27] is the client the app that is requesting
[65:30] access for example we have a uh social
[65:34] media app let's say it's Facebook and it
[65:36] is requesting access for your contacts
[65:39] from your Google account so in this case
[65:41] client is your client in this case is
[65:44] Facebook who is the resource server in
[65:46] this case it is your Google account
[65:49] which is the Google server the resource
[65:51] server is the authorization server this
[65:54] is the server who issues the token the
[65:57] token for authenticating the user this
[66:00] is the token that is issued by the
[66:02] authorization server after
[66:03] authenticating the user so this is how
[66:05] the typical flow of O 1.0 look like so
[66:10] we are still talking about wor 1.0 we
[66:13] will we are yet to reach the wor 2.0
[66:15] which came after this for a couple of
[66:17] reasons that we'll discuss this is what
[66:20] the what 1.0f flow looked like first the
[66:23] client redirects the user redirects the
[66:26] user to the authorization server OD
[66:29] server okay redirects the client to the
[66:31] OD server the client the client who is
[66:34] the client in this case it is Facebook
[66:37] Facebook redirected you to the
[66:39] authorization server now what happens
[66:41] next the user authenticates and grants
[66:43] permission you click on yes I allow and
[66:46] these are the permissions that I want to
[66:48] give this server and you do that after
[66:52] that is successful in the third step the
[66:54] authorization server the server that you
[66:57] authenticated that you give all the
[66:59] permissions to that authorization
[67:01] servers sends token to the client client
[67:04] who is this client in this case it is
[67:06] Facebook it sends the token to Facebook
[67:09] now the client uses the token whatever
[67:12] token it got from the authorization
[67:15] server it uses the token to access the
[67:17] resources what is the resource in this
[67:19] case your context which is in your
[67:21] Google server so that's how Facebook a
[67:24] client get access to another platform
[67:27] which is Google in this case another
[67:29] platform's resource which are contacts
[67:31] in this case programmatically without
[67:33] you sharing the password with specific
[67:35] set of permissions so oath 1.0 solved
[67:39] this problem in a very beautiful way
[67:41] which eradicated the problem of sharing
[67:44] the password to share access but then
[67:47] the oath 1.0 protocol evolved and we
[67:51] ended up with oo 2.0
[67:55] which came around 2010 or so oath 1.0
[67:59] was pretty revolutionary it was pretty
[68:03] useful but it had some limitations one
[68:06] of this was it was one of it was it was
[68:09] very complex for developers to implement
[68:12] the whole flow was pretty complicated
[68:14] for developers at that time second it
[68:17] used cryptographic signature it used
[68:20] cryptographic signatures which was very
[68:22] error prone so these are the two
[68:24] limitations technical limitations that
[68:27] what o 2.0 did was first thing it
[68:31] introduced beer tokens which is much
[68:35] much much more simpler in the whole o
[68:39] workflow it is more vulnerable but it
[68:41] made implementations more simple second
[68:45] it allowed developers it allowed
[68:48] developers to choose flows based on the
[68:50] app type depending on whether the your
[68:54] app is a mobile or it is a server side
[68:57] app or it is a device only app or like
[69:00] for example device code app for example
[69:03] Smart TV depending on different
[69:05] different use case depending on your
[69:07] device that you are using these
[69:08] techniques on it it provided different
[69:11] flows a couple of flows that you might
[69:15] uh hear is au code flow authorization
[69:19] code flow for server side apps server
[69:22] side apps second implicit flow implicit
[69:24] flow for browser based apps which is now
[69:28] discouraged due to security risks third
[69:31] client credentials flow for machine to
[69:34] machine communication machine to machine
[69:36] communication like communication between
[69:38] two servers without any involvement of
[69:41] user or browsers or any human
[69:43] interactions and fourth is device code
[69:46] flow device code flow is used in in
[69:49] devices where we have limited input
[69:51] where we don't have uh inputs like
[69:54] keyboards and Mouse and all for example
[69:57] one of a major example is smart TV smart
[70:00] TV authentication uses a flow called
[70:03] device code flow okay and o 2.0 came
[70:06] with all these features it came with bar
[70:08] token and it came with all these
[70:10] different types of flows for different
[70:11] types of devices depending on where you
[70:14] are implementing your authentication but
[70:17] one thing that I missed to say here was
[70:19] O was great for authorization was great
[70:23] for authorization but but it did not
[70:27] solve the issue of authentication so if
[70:30] you remember authentication is providing
[70:32] an identity saying who you are and
[70:34] authorization is saying what can you do
[70:37] what all permissions do you have what
[70:39] all capabilities do you have in the
[70:40] platform and authentication is who are
[70:43] you in the platform what is your
[70:44] identity what is your name what is your
[70:46] ID and all and authorization is what is
[70:48] your permission okay so o solved the
[70:51] issue of authorization using delegation
[70:54] but it did not solve the issue of
[70:56] authentication so that's when in
[70:59] 2014 or so people came up with open ID
[71:04] connect or simply called oidc which was
[71:08] built on top of O 2.0's security
[71:11] mechanisms to fill the gap of
[71:14] authentication in the whole
[71:15] authorization workflow so this is how it
[71:19] works what oidc did on top of oath was
[71:23] open ID connect extended o 2.0 by
[71:28] introducing what you call it ID token we
[71:30] did not have that in O 2.0 and the ID
[71:33] token was typically a JWT we have
[71:36] already discussed JWT for the reasons
[71:38] for reasons like this because we will
[71:40] keep coming across JWT is in multiple
[71:42] areas of authentication and
[71:44] authorization that's why we discussed
[71:45] about jws in the initial part of the
[71:47] video so what open ID connect did was it
[71:50] introduced a concept called ID token in
[71:53] the O 2.0 workflow
[71:55] an ID token was nothing but a JWT which
[71:59] had information like user ID when they
[72:02] logged in which happened because of the
[72:04] field issued at and the issuing
[72:06] authority who issued the token who was
[72:10] the authority who was the platform that
[72:12] issued the token to this user and all
[72:14] this information that was in the
[72:17] JWT the JWT also had information like
[72:19] the user's name and the users email and
[72:21] all the information that the needing
[72:25] party once from the other platform and
[72:27] because of open ID connect now you can
[72:30] go to any platform and major pretty much
[72:33] all the platforms have this feature now
[72:35] you can do sign in with Google sign in
[72:37] with Facebook sign in with Discord and
[72:40] those features use open ID connect
[72:43] behind the scenes to take your identity
[72:46] from let's say you do sign in with
[72:48] Google so what happens is it takes your
[72:51] identity your email and your Google
[72:54] image your Google profile picture your
[72:55] name and all whatever the profile
[72:57] information it asks for it takes your
[73:00] identity from Google and it stores in
[73:04] their database or it just uses that to
[73:07] identify you to authenticate you using
[73:09] Google without having its own
[73:11] authentication mechanisms so that's the
[73:14] use of open ID connect it introduced a
[73:17] layer of identification on top of O 2.0
[73:21] so this is how a typical open ID connect
[73:24] based workflow works works first thing
[73:26] the client in this case so let's say you
[73:29] went to a platform you went to a
[73:31] platform for note taking the client and
[73:35] you click on sign in with Google so this
[73:37] client the not taking app it redirects
[73:40] you to the authorization server we
[73:43] discussed about authorization server
[73:44] just before it redirects you to the
[73:47] authorization server the user logs in
[73:50] into the Google account since they did
[73:53] sign in with Google they log Lo in using
[73:55] the Google account from the Google's
[73:57] authorization server not from the
[73:59] client's server they do it from the
[74:01] Google's authorization server they login
[74:03] they provide whatever permissions that
[74:05] was asked by the client for example
[74:07] reading the users email or the name or
[74:10] the profile picture whatever you grant
[74:12] those permissions and the authorization
[74:14] server sends two things a authorization
[74:18] code an authorization code and an ID
[74:22] token back to the client to the not
[74:25] taking platform then what the client
[74:27] does in the second step it uses the code
[74:30] and an ID token is optional at this
[74:32] stage in some workflows and when the
[74:35] client uses the Au code the
[74:37] authorization code in the Second Step It
[74:39] exchanges the authorization code with
[74:42] the server with the with the resource
[74:45] server for a access token for a access
[74:48] token on behalf of the user and an ID
[74:51] token if did not get the ID token in the
[74:53] first s it gets an ID token toen in the
[74:55] second step and the ID token will have
[74:57] jws and inside the JWT it will have the
[75:00] users's ID users name different values
[75:03] of the user and the access token using
[75:05] the access token the not taking server
[75:08] the client can do different different
[75:10] operations on behalf of the user in the
[75:14] resource server so now let's say the not
[75:17] taking server asked for Google keeps
[75:19] access okay all the notes that you have
[75:22] in your Google keep it ask for that
[75:24] access during the authorization workflow
[75:26] so and you granted that access now when
[75:29] everything is done it uses the Au code
[75:32] to get this access token now the note
[75:34] taking server can store this token this
[75:36] access token and it can get all your
[75:39] notes from Google server using this
[75:41] access token on behalf of you now that's
[75:45] the use of open ID connect now the
[75:48] client platform the not taking platform
[75:50] can authenticate on behalf of you it can
[75:55] pose as you it can appear as you to the
[75:57] Google server and it can ask for stuff
[76:00] whatever the stuff it asked permission
[76:02] from you not any uh kind of stuff only
[76:06] the stuff it has permission for in this
[76:08] case all the notes from your Google keep
[76:10] okay that's how the whole workflow works
[76:12] so you can imagine or 2.0 and open ID
[76:16] connect together as security guards or
[76:20] key makers of the digital age of the
[76:22] digital Modern Age they ensure that no
[76:26] one not a user or a platform gets more
[76:30] access than they need or then they have
[76:33] asked for in the first place from the
[76:35] user so they only get access to those
[76:38] resources that they have access for that
[76:40] they have permission for and protocols
[76:43] like o 2.0 and open ID connect make sure
[76:45] that it happens it stays like that and
[76:49] together these two revolutionary
[76:51] technologies have transformed the
[76:53] internet from a password sharing
[76:55] chaos into a secure into a secure modern
[76:58] interconnected system and because of
[77:01] these two technologies we have so many
[77:03] new features in so many platforms that
[77:06] we can integrate one system into another
[77:08] we can do different types of uh resource
[77:11] sharing we can type do different types
[77:13] of permission sharing and all those
[77:15] different things that can happen because
[77:17] of O 2.0 and open ID connect now the
[77:20] question is when should you use which
[77:23] type of authentication now that we
[77:24] discussed the four major types of
[77:26] authentication that we use uh in the
[77:28] modern age that you should be aware of
[77:31] as a backend engineer which technique
[77:33] which type of authentication that you
[77:35] use in which kind of situation so this
[77:39] can help you decide on that so these are
[77:42] some of the thumb rules stateful
[77:44] authentication using a session ID or a
[77:47] GW taken and a persistent storage you
[77:49] use stateful authentication for
[77:52] typically all your web app based
[77:54] authentication work workflows uh which
[77:56] comprise of pretty much a large portion
[77:59] of our SAS based models right that's a
[78:02] stateful authentication is ideal for
[78:04] that kind of scenario where user
[78:07] specific session data is stored on the
[78:09] server okay State stateless
[78:12] authentication is ideal for apis or
[78:15] scalable systems which have distributed
[78:17] servers all over the world and where
[78:20] tokens carry users info or users data we
[78:23] have o authentications
[78:25] this is ideal for third party
[78:26] Integrations and providing login via
[78:30] external providers like Google Facebook
[78:32] Discord and all we have API key based
[78:34] authentication which is ideal for server
[78:36] to server or machine to machine
[78:38] communication or a let's say single
[78:41] purpose client access to apis so that's
[78:44] pretty much all the four kinds of
[78:46] authentication and a simple thumb rule
[78:48] to decide you on when to use what in my
[78:51] experience you will use stateful
[78:54] authentic and stateless authentication
[78:56] most of your times when you're building
[78:58] your apis okay and with that we have
[79:01] pretty much talked about everything that
[79:03] you need to know as a backend engineer
[79:05] about authentication that you need to
[79:08] understand about authentication and now
[79:10] we can move on to authorization this is
[79:13] not as vast as authentication but just
[79:16] you can still get an high level idea of
[79:19] what it is about as I have already
[79:21] mentioned the the on line explanation of
[79:24] of authorization is authentication is
[79:27] basically the who which means who the
[79:30] identity of the user and authorization
[79:32] is the permissions of the user what a
[79:35] user can do and authentication is who
[79:38] the user is in the platform those are
[79:41] the two questions that can help you
[79:43] understand the difference between
[79:44] authentication and authorization now
[79:46] moving on to authorization what was the
[79:48] need of it why did people come up with
[79:51] this concept called authorization
[79:53] circling back to our example let's say
[79:56] we have a user that logged into our
[79:59] system we have a server
[80:01] and let's say it's a not taking platform
[80:05] it's a not taking platform and the user
[80:07] logged into our platform or logged into
[80:09] our server using the appropriate
[80:11] credentials so it provided the email or
[80:14] password or whatever the credentials
[80:16] need are and it authenticated itself
[80:18] into the platform now it can create
[80:21] notes it can delete notes it can update
[80:23] notes whatever the typical function it
[80:25] of a not teing platform is that's one
[80:27] part second part comes is you as the
[80:30] creator of this platform is a creator of
[80:33] this platform you need to your platform
[80:36] has an ability or let's say a delete
[80:38] feature and the delete feature actually
[80:41] does not delete the note permanently it
[80:43] stores the note in kind of a recycle bin
[80:46] or a trash can so the user has the
[80:50] ability they can either delete it
[80:53] permanently or it will will get
[80:55] automatically deleted after 30 days
[80:57] after 30 days let's say all these notes
[81:00] move into another Zone they get deleted
[81:02] for the user but it don't get
[81:05] permanently deleted from the database
[81:07] they move into another Zone let's call
[81:10] this dead zone it all the nodes after 30
[81:13] days they move into this Zone called
[81:16] Dead Zone okay and now the requirement
[81:19] is you as a creator of the note taking
[81:21] platform you want to is these notes
[81:25] programmatically using another UI called
[81:27] admin UI so you are the administrator
[81:29] you're the Creator UI or another UI
[81:31] called Creator UI you as an
[81:33] administrator of this platform or a
[81:35] creator of this platform want to have
[81:39] some permission some capability which
[81:42] are not granted to all the users of this
[81:44] platform which are not granted to every
[81:47] user you want special permissions for
[81:49] this platform and you want to create
[81:51] another UI for yourself in for this case
[81:54] one solution for that is one solution
[81:56] for that is you can let's say come up
[82:00] with a random string and you can send
[82:03] the string with each API and using that
[82:06] you can say that okay so uh the server
[82:10] will identify that this is coming from
[82:12] the Creator give the access to those
[82:14] capabilities which are not accessible to
[82:16] all the users now the problem with that
[82:18] is this is this has security flaws since
[82:21] you are sending this special string this
[82:23] is this god mode string in your apis if
[82:26] someone intercepts this string they get
[82:30] hold of the string they can do a lot of
[82:32] uh disastrous thing to your platform
[82:34] they can entirely clean the DB they can
[82:37] mess with other users data they can do a
[82:39] lot of Stu there is a huge security risk
[82:42] with this approach that is the first
[82:44] part the second part is what if you want
[82:47] to give the same level of access the
[82:49] same level of special access to other
[82:51] users other users let's say to your
[82:53] friends are people who regularly
[82:56] maintain the platform you want to give
[82:58] them these special permissions so now
[83:01] you have to either give that string to
[83:04] them or you will create more strings and
[83:08] add the support in your server to allow
[83:10] for those strings for the special
[83:11] permissions now as you can see the
[83:14] system just got more complicated than it
[83:16] was before and it is very difficult to
[83:18] manage the access now and it is more
[83:21] prone to security flaws use cases like
[83:24] this use cases like this I have
[83:26] oversimplified the use case but all in
[83:29] all what you can see is
[83:31] providing specific
[83:34] permissions providing specific
[83:36] permissions to specific users on a
[83:40] platform is basically called
[83:44] authorization what authorization means
[83:46] is not all users in the platform have
[83:49] the same level of access not all users
[83:52] can do the can do the same thing some
[83:56] users have different capabilities some
[83:58] users have more capabilities some users
[84:00] have less capabilities some users have
[84:02] completely different set of capabilities
[84:04] than the other users and if you're
[84:06] building a multi-tenant architecture
[84:08] let's say you are providing users to
[84:11] create organizations and in that
[84:13] organization you want users the admin to
[84:16] provide different permissions to
[84:18] different kinds of members so you want
[84:21] to provide you want to provide the admin
[84:23] the capability so that the admin can
[84:26] assign read or write permission to some
[84:28] users and only read permissions to some
[84:30] users so because of the need of these
[84:33] kinds of scenarios people came up with
[84:36] authorization techniques and one of the
[84:38] most famous ones that we use still in
[84:42] the modern age that you as a backend
[84:44] engineer should be familiar with is
[84:46] arback which stands for role based
[84:50] Access Control okay and it's called role
[84:52] based access control because this this
[84:54] is how it typically Works in a typical
[84:56] platform we have different roles one can
[84:59] be a user role it can be an admin role
[85:01] it can be a moderator role we have
[85:03] different roles and different roles are
[85:05] assigned different set of permissions
[85:07] let's say a user role is only assigned
[85:11] read permission admin role is assigned
[85:13] read and write permission same way a
[85:17] moderator role is only assigned read and
[85:20] write permission depending on the role
[85:23] and you can create create your own
[85:24] custom roles with own with its own set
[85:27] of permissions on different different
[85:29] kinds of resources let's say a notes
[85:32] users have read write and delete but on
[85:35] a different resource let's say accessing
[85:37] The Dead Zone notes that permission is
[85:41] only provided to admin you can go as
[85:44] granular as you want using different
[85:47] roles and permissions and that's all
[85:49] there is to it in our back and
[85:51] authorization so this is how a typical
[85:53] workflow works so in a platform a user
[85:56] registers or a user signs up and the
[85:59] server assigns it a role let's say it
[86:02] assigns it a user role or depending on
[86:05] the use case it assigns it a admin role
[86:08] and in the subsequent request once the
[86:10] user sends its token or it could be
[86:12] session ID using stateful session ID
[86:15] using stateful authentications or a JWT
[86:17] using stateless authentication whatever
[86:19] the means of authentication it is it
[86:21] sends its identification
[86:24] and the server can deduce what is the
[86:27] role of the user using that token or it
[86:30] can do a database lookup and see what
[86:32] the assigned role of that user is
[86:35] whether the role is user or the role is
[86:37] admin and depending on the role of that
[86:40] user that is deduced early in the
[86:43] request cycle and it is passed on to the
[86:45] next set of middlewares uh we'll talk
[86:48] about middleware and how the middleware
[86:49] chain works in the in a future video but
[86:52] imagine in the first entry point the
[86:54] server checks your uh your identity and
[86:57] checks your role and it attaches that
[87:00] information so that the next set of code
[87:03] the next set of logic that next set of
[87:05] logic can have access to this
[87:08] information so that they can decide
[87:09] whether whether a user has access to the
[87:13] dead zone notes and the user will have
[87:16] access to the dead zone notes if the
[87:18] role is admin and if the user role is uh
[87:21] user if the role is user then the API
[87:25] will fail and it will the server will
[87:26] send an error called forbidden with
[87:28] status 403 which means you don't have
[87:31] enough permission to perform this task
[87:34] or access this resource that's the whole
[87:36] idea of arback role based access control
[87:39] and that's pretty much all you need to
[87:41] know about authorization and our back
[87:44] since we are talking about
[87:45] authentication authorization and it's in
[87:48] the context of back and Inus two things
[87:51] that I want people to know these two
[87:53] things
[87:54] is sending appropriate error messages in
[87:57] the authentication workflow and some
[87:59] info about timing attacks so the first
[88:01] thing error messages during the course
[88:03] of authentication there will be
[88:05] instances when you have to send messages
[88:08] to the client the user logs in with a
[88:11] certain email and you could not find
[88:13] that email in your database and you send
[88:15] a very helpful message called user not
[88:17] found or let's say the email was found
[88:20] but the password was incorrect so you
[88:22] sent a friendly message called incorrect
[88:24] password the same way the user tried
[88:27] invalid credentials
[88:29] for sometimes for invalid credential for
[88:32] a few times and you send a message
[88:34] account locked due to too many failed
[88:36] attempts and while these messages are
[88:38] helpful for legitimate users they also
[88:42] provide attackers with clues for example
[88:45] if the error indicates user not found
[88:48] the attacker learns that the username
[88:50] does not exist and if they're trying to
[88:53] breach users some users account they
[88:56] will move on to the next user they will
[88:58] try with a different email and they will
[89:00] keep moving on to the next users if they
[89:02] have a certain list of users they that
[89:05] they want to breach the same way if you
[89:08] send a message called incorrect password
[89:11] now the attacker knows that the username
[89:13] was correct and now they only have to
[89:15] breach the password so they will try a
[89:18] list of brute passwords using brute
[89:21] forcing or dictionary attacks and they
[89:23] will there attack surface will increase
[89:26] because they had some kind of
[89:28] confirmation from you as a server as a
[89:30] backend engineer you should be aware
[89:32] that never send specific messages when
[89:35] it is about authentication right never
[89:37] send friendly messages like these always
[89:40] keep any message related to
[89:43] authentication generic so you can do you
[89:46] can save authentication failed you can
[89:49] do authentication failed for all the
[89:51] three cases does not matter what happens
[89:54] what kind of uh authentication failure
[89:57] happens always send a generic message to
[89:59] the client so that the attacker is
[90:02] always uh confused if if it's an
[90:04] attacker it's confused that what is the
[90:08] next set of actions it they should take
[90:10] to breach the system that's one
[90:12] important thing you have to remember
[90:14] always send generic error messages
[90:17] during your authentication workflow
[90:19] during your authentication life cycle do
[90:21] not send friendly client friendly or
[90:23] user friendly error messages
[90:25] particularly in this workflow you can
[90:28] send user friendly error messages during
[90:30] other workflows like validations or
[90:32] other apis in the security World there
[90:34] is another kind of attack even though it
[90:37] is rare it is called a timing attack and
[90:41] how it works is in a typical
[90:44] authentication workflow when the user
[90:46] submits their credential the email and
[90:50] the password first the server verifies
[90:53] the the username or the email or the
[90:56] username whatever it is provided for the
[90:58] first field it verifies it if it tries
[91:01] to find if it exists if the user exists
[91:03] in the platform then the next step is if
[91:07] they are handling it they check if the
[91:08] account is locked or if the account is
[91:10] suspended for a few time because of a
[91:13] couple of invalid credentials that the
[91:16] user has tried with in the near past so
[91:20] servers have this mechanism where they
[91:23] lock a a particular user account for
[91:25] some time for 2 minutes or 4 minutes or
[91:28] a day if they try too many invalid
[91:32] authentication attempts so the second
[91:34] step is first step is find user second
[91:37] step is check if they are locked okay if
[91:40] they are not locked third step is
[91:43] comparing the password the provided
[91:45] password with the stored hash the stored
[91:50] hash that the server has stored in the
[91:52] database because passwords are not
[91:55] stored in plain text when you sign up
[91:57] into a platform your password is taken
[92:00] they're hashed into a particular
[92:02] cryptographically safe string then they
[92:05] are stored in the database and there is
[92:07] no way to get the plain text value of
[92:09] that password even for the server right
[92:11] the server can only encrypt that
[92:14] password in into a particular string and
[92:17] then it can store that password so that
[92:19] so that the next time you provide your
[92:21] password it can compare it can hash that
[92:25] password it can encrypt that password
[92:26] into the same form it can fetch the
[92:30] previously stored password from the
[92:32] database and then it can compare those
[92:34] two that's the way servers check if the
[92:38] password is correct or not that's the
[92:40] typical workflow of checking if the user
[92:42] has provided correct password or not
[92:45] they take the provided password they
[92:46] hash it using the same algorithms using
[92:49] the same key and they check that version
[92:52] with the stored hashed version in the
[92:53] the database and they check if they are
[92:55] same or not they're not same then the
[92:57] password is incorrect okay that is the
[92:59] third step check password and now the
[93:01] problem here is if the username is
[93:04] invalid if the username is invalid in
[93:07] the first step the system will terminate
[93:09] there only and you will get uh some
[93:11] response that user not found and that
[93:14] will have a faster response time as
[93:17] compared to the system failing at the
[93:20] third step at the third step where
[93:22] username is is valid but the password is
[93:25] incorrect In this case the response will
[93:28] have some kind of delay because it
[93:30] failed in the third step and the system
[93:33] will take a little longer due to the
[93:35] additional step of hashing the password
[93:37] hashing the password takes a little
[93:40] longer than doing the other operations
[93:42] that's why if the username is invalid
[93:46] the system will have a faster response
[93:48] if the password is invalid system will
[93:50] have a little delay in the response and
[93:53] use using that parameter that delay
[93:55] whatever 200 milliseconds or whatever
[93:57] the delay is attackers can can find out
[94:01] whether that username was correct or not
[94:04] or at what step the server failed to
[94:07] authenticate and they can find if the
[94:09] usern name was invalid or the password
[94:11] was invalid and they can use this
[94:14] strategy and they can use this
[94:16] information to further strategize their
[94:20] attack plan they can decide whether to
[94:23] Target on the username or to Target on
[94:25] the password based on brute force or
[94:28] dictionary attacks and all so what you
[94:29] can do is as a backend engineer to
[94:32] defend against these kinds of timing
[94:35] attacks you can you have to make sure
[94:37] that authentication systems must
[94:39] introduce measures to equalize the
[94:41] response times one method you can use is
[94:44] constant time operations there are some
[94:47] cryptographically secure constant time
[94:49] comparison functions for password hashes
[94:51] these functions ensure that execution
[94:53] time does not vary based on the input
[94:57] similarity that is one method you can
[94:59] use the second method that you can use
[95:02] this you can simulate a response delay
[95:06] uh using whatever programming language
[95:07] that you're using if you're using node
[95:09] just you can do set timeout or if you're
[95:11] using goang you can do time do sleep so
[95:14] you can do a simulation so that even in
[95:17] case of username not matching the system
[95:20] does not send a response immediately it
[95:23] simulates some kind of response like 200
[95:25] milliseconds of delay and then send a
[95:27] response so that the attackers cannot
[95:29] measure the timing differences between a
[95:31] username failing and a password failing
[95:34] because you are simulating a fake delay
[95:36] but these are the two major kinds of
[95:39] security related information that you
[95:41] should have in mind while you are
[95:42] implementing authentication and
[95:44] authorization and with that that's all
[95:47] about authentication and authorization
[95:49] that you should know as a backend
[95:51] engineer and in the next video we will
[95:53] move on to validations and
[95:55] transformations