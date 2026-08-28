# 8. Authentication and Authorization for Backend Engineers

**Channel:** Sriniously — [watch on YouTube](https://www.youtube.com/watch?v=A95rliroC8Q)
**Duration:** 95:56 (5756s) | **Uploaded:** 2024-12-23 | **Views at capture time:** 124,262
**Series:** "Backend from first principles" (video 8/25)

From the description: *"In this video we understand what is authentication and authorization, where do we use it, why do we use it and the importance of it."* The video has no chapter markers; the section breakdown below follows the talk's own structure as delivered. The presenter draws live on an Excalidraw-style infinite whiteboard canvas throughout (dark background, colored ink) with a small webcam picture-in-picture in the corner — all screenshots below are frames captured directly from that canvas.

Resources the creator links in the description: [PortSwigger — Access Control](https://portswigger.net/web-security/access-control), [PortSwigger — Authentication](https://portswigger.net/web-security/authentication), [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), [jwt.io](https://jwt.io/), [FusionAuth blog](https://fusionauth.io/blog/category/education/), [Ping Identity — Authorization Methods](https://www.pingidentity.com/en/resources/identity-fundamentals/authorization/authorization-methods.html), [Wikipedia — Hash function](https://en.wikipedia.org/wiki/Hash_function), [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), and the [OWASP Cheat Sheet Series index](https://cheatsheetseries.owasp.org/index.html) — the description itself calls this last one "a VERY good resource to master everything related to security overall" (written text in the video description, not spoken in the video).

**Note on ASR/quote discipline:** quotations below are verbatim from the auto-generated captions (see `transcript.md` for the full text and a list of known ASR mis-transcriptions, e.g. "jws"/"gwts" → JWT, "wor"/"au" → OAuth, "arback" → RBAC, "karos" → Kerberos). Garbled phrasing is paraphrased rather than "corrected" inside quotation marks.

---

## 1. Introduction: Defining Authentication and Authorization [0:00 – 1:54]

The presenter opens by calling this "my favorite topic," and gives the two-sentence summary that frames the entire video:

- **Authentication** = "a mechanism to assign an identity to a subject" — it answers the question **"who are you"** in a given context (a platform, an operating system, a phone — "anything").
- **Authorization** = the process of finding the answer to **"what can you do"** in that context — "all your capabilities all your permissions."

The video promises a "general high level and Technical understanding" of how authentication and authorization work, their importance, and the components that build up the full flow — starting with historical context before moving into technical depth.

---

## 2. Historical Context of Authentication [1:54 – 18:27]

### 2.1 Pre-industrial trust and wax seals [1:56 – 6:31]

![Village elder / handshake diagram, 3:38](images/01_village_elder.jpg)
*[3:38] Whiteboard: a cloud/blob shape labeled "Authenticate" with an arrow to a stick figure — representing a trusted person vouching for another.*

- **Pre-industrial societies:** authentication was "pretty intrinsic" / implied. A person's identity was the same as "the subject's recognition" — someone already respected in the community (a **village elder**) could vouch for a person, and deals were "sealed with a handshake," an act symbolizing mutual recognition and agreement. This was "a form of auth authentication based on human contextual trust" — purely trust-based (the "something you have" / "something you know" principles are introduced later, starting with the wax seal below).
- **Why it broke down:** as populations grew and interactions extended beyond familiar circles, "implicit trust mechanisms fail to scale" — a village elder trusted in one community has no standing in another community, country, or continent. This "marked the beginning of the search for explicit authentication."

![Wax seal diagram, 6:30](images/02_wax_seal.jpg)
*[6:30] Whiteboard: a round wax-seal shape with an embossed pattern, labeled with fragments of "Medieval period."*

- **Medieval period — seals:** society needed a system that scaled beyond personal recognition, so people came up with the **wax seal** — "one form of early cryptographic mechanism," a uniquely patterned stamp put on documents that acted as a signature (a precursor to today's digital and handwritten signatures). Seals "function as the first widely adopted authentication tokens" — a physical representation of identity that relied on **possession** ("something you have").
- **Seal forgery = the first authentication bypass attack:** seals had vulnerabilities and "were prone to forgery," marking "the first recorded instance of authentication bypass attacks." A bypass attack is defined as "skipping the authentication with malicious intents." Forging seals for malicious intent during the medieval period led to more sophisticated countermeasures like **watermarks** and **encrypted codes** used in trade documentation — "setting a foundation for cryptographic thinking."

### 2.2 Pass-phrases and the telegraph era [6:31 – 9:01]

- **Industrial Revolution:** as machines and communication systems progressed, the **telegraph** became critical infrastructure, creating a need for secure message validation. Telegraph operators used pre-agreed **pass phrases** (an early form of shared secret) — static strings, "not dynamic," used as a pass among operators.
- **Principle shift:** this moved authentication's underlying principle from **"something you possessed"** (a wax seal / token you show) to **"something you know"** — "which is inside your brain or in some form of communication either written or verbal." This is described as "much better in terms of security" and is the direct ancestor of the modern password (then called "pass phrases").

### 2.3 The digital era: mainframes, password storage, hashing [9:01 – 11:24]

![Telegraph / mainframe-CTSS diagram, 9:36](images/03_telegraph_mainframe.jpg)
*[9:36] Whiteboard (drawn continuously from the previous subsection, still visible here): "Telegraph" label with an arrow, "pass phrase," the quoted phrase "something you know," and "Computation ≡ Mainframes → 20th CTSS."*

- **1961 — MIT's Project MAC:** researchers working on **Compatible Time-Sharing Systems (CTSS)** introduced the concept of passwords for multi-user systems, aiming to let multiple users share a computer "without sharing a user's data between each other."
- **The first password-storage vulnerability:** CTSS stored passwords in **plain text** — a critical vulnerability that came to light when someone printed the password file (since it was a plain-text file, it could simply be printed). "This incident marked the Genesis of secure password storage mechanisms" — the origin of the now-standard philosophy that passwords should never be stored in plain text.
- **Hashing emerges:** this incident motivated innovations like **hashing** — cryptographic algorithms that "transformed passwords into irreversible fixed length representations." The presenter's plain explanation: a hashing algorithm takes a plain-text string, does some computation, and returns a hashed string of **fixed length regardless of input length** ("it does not matter you provided a three character string or a 100 character string, the length of the hash will stay the same") and is **deterministic** — "it will provide you the same result for the same string every time." Authentication in this era began to align with **confidentiality, integrity, and availability** — "the core tenets of information security."

### 2.4 Asymmetric cryptography and Kerberos [11:42 – 13:05]

![Hashing + Diffie-Hellman diagram, 12:23](images/04_hashing_dh_pki.jpg)
*[12:23] Whiteboard: password-storage/hashing icons (an oval, a box, and a cloud connected by arrows) plus "1970 D-H [Diffie-Hellman], Asymmetric Comm[unication]," and a box-arrow-box sketch. (PKI is discussed verbally in the transcript around this point but is not itself lettered on screen in this frame.)*

- **1970s:** an explosion in cryptographic research, driven by **Whitfield Diffie and Martin Hellman**, whose **Diffie–Hellman key exchange** introduced **asymmetric cryptography** — enabling two parties to establish a shared secret over an untrusted medium. Asymmetric cryptography "became the backbone of modern authentication protocols" and underlies **PKI (Public Key Infrastructure)** systems.
- **Kerberos:** this era also gave rise to protocols like **Kerberos**, which introduced **ticket-based authentication**, relying on trusted third parties to issue tickets that verify both user and service identity — described as "a precursor to token based authentication system that we have now."

### 2.5 MFA and biometrics (1990s) [13:05 – 15:01]

![MFA three-factor diagram, 14:27](images/05_mfa.jpg)
*[14:27] Whiteboard: "1990 → [something]," "MFA," and three numbered factors: "1) You know – P[assword],Pi[n]," "2) You have – a, OTP," "3) You are – Fi[ngerprint], Ret[ina]."*

- **1990s — MFA:** as the internet grew, simple username/password systems weren't strong enough against **brute-force** and **dictionary attacks**. **Multi-factor authentication (MFA)** combined three principles:
  1. **Something you know** — passwords or PINs
  2. **Something you have** — smart cards or OTP (one-time password) generators
  3. **Something you are** — biometric data such as fingerprints or retina scans
- **Biometric authentication** emerged as "a groundbreaking development," leveraging pattern-recognition algorithms and statistical models to identify users by unique physical traits. However, biometric systems introduced their own challenges: **false positives, false negatives, and template security** — "biometric security was not the one-step solution for all the problems."

### 2.6 21st century and the future of authentication [15:01 – 18:30]

![21st-century authentication list, 16:24](images/06_21st_century.jpg)
*[16:24] Whiteboard: "21st Century, Cloud/mobile/API," and a numbered list: "1) OAuth 2.0, 2) JWT, 3) Zero trust framework, 4) Passwordless…"*

- **21st century:** the rise of **cloud computing, mobile devices, and API-based architectures** demanded advanced authentication frameworks. The important components that emerged and are still used today: **OAuth 2.0, JWT, Zero Trust architecture,** and **passwordless authentication** (e.g., **WebAuthn**), which "eliminate passwords entirely, relying on public key and private key stored in hardware devices."

![Future-of-authentication diagram, 18:30](images/07_future_of_auth.jpg)
*[18:30] Whiteboard: "1) Decentralized – Blockchain, 2) Behavioral [Biometrics], 3) Pattern [Post-]Quantum Cry[ptography]," with a circle drawn around the last item for emphasis.*

- **Candidates for the future (as of recording):**
  1. **Decentralized identity** — built using technologies like **blockchain**; "still in early stages," "promising and a potential candidate."
  2. **Behavioral biometrics.**
  3. **Post-quantum cryptography** — the idea that once quantum computers are used heavily, they will break current cryptographic algorithms (e.g. **RSA** and other public/private-key algorithms) that are currently too hard to break with today's hardware. Post-quantum cryptography refers to "cryptographic techniques that are even secure for quantum computers" — some already exist "as of my knowledge."

This closes the historical section: "pretty much all the historical context that we have of authentication."

---

## 3. Three Core Building Blocks: Sessions, JWT, Cookies [18:30 – 41:10]

Before diving into authentication types, the presenter introduces three components that recur throughout the rest of the video: **sessions, JWTs, cookies.**

![Sessions/JWT/Cookies intro + HTTP background, 21:00](images/08_components_intro.jpg)
*[21:00] Whiteboard: a title bubble "Sessions, JWT, Cookies," and below it a client box — "HTTP" — server box diagram, annotated "Stateless" and "Dynamic."*

### 3.1 Sessions [19:01 – 26:06]

- *(The presenter notes this recaps ground covered in an earlier video in the series: "if you have watched my HTTP video then you'll understand what I'm talking about.")*
- **HTTP's statelessness:** HTTP was designed **stateless** — "HTTP treated every request as an isolated interaction," with no memory of past exchanges; every request had to carry all the information needed for the server to do its job. This was fine for the early, mostly-static web (static pages, static images, read-only content) where "people did not need continuity... between different requests."
- **The bottleneck:** as the web evolved into **dynamic content**, statelessness became a bottleneck — e-commerce sites need to remember cart items, and users need to stay logged in while navigating between pages. This "marked the beginning of stateful interactions in the web."
- **What a session is:** a way to establish **temporary server-side context** for each user — some memory the server keeps so it recognizes the user on their next request.

![Session ID / cookie / expiry flow, 24:06](images/09_session_flow.jpg)
*[24:06] Whiteboard: numbered steps "2) Session:ID" with a cookie/browser icon and arrow back to the server, and "3) 15 mp[minutes]" (expiry example).*

- **How sessions work (3 phases):**
  1. **Session creation** — when a user logs in, the server creates a unique **session ID** and stores it alongside relevant user data (role, cart items, whatever the server needs repeatedly) in a **persistent store** — a database, or **Redis** (an in-memory store, versus a database's file-based persistent store).
  2. **Session ID delivery** — the session ID (a unique key) is sent to the client (the browser) as a **cookie**. Every subsequent client request includes that cookie, so the server can use the session ID to fetch the stored data.
  3. **Expiry** — sessions are short-lived; e.g. if the expiry is **15 minutes**, after that the session ID sent by the user is expired, and the server creates a fresh session and cookie.

![Session storage evolution, 25:39](images/10_session_storage.jpg)
*[25:39] Whiteboard: "3) 15 mp[minutes]" (the expiry example from the diagram above) followed by "File. → DB →," a "Redis" oval, and a "Distributed Mem[ory]" oval.*

- **Storage evolution of sessions:**
  1. **File-based sessions** (earliest) — simple, but suffered scalability issues as user counts grew.
  2. **Database-backed sessions** — sessions moved to databases for faster lookups and persistence across server restarts.
  3. **Distributed/in-memory stores** — **Redis** or **Memcached** ("mcast"), both in-memory stores (data in RAM vs. hard disk), used because they're comparatively faster than DB lookups. "We still use sessions even today for the same purpose."

### 3.2 JWT [26:06 – 38:26]

![JWT emergence: bottleneck → 2015 formalization, 28:20](images/11_jwt_emergence.jpg)
*[28:20] Whiteboard: box-and-cloud icon, "1) Memory, 2) Replicate[/Replication]" pointing at a "Latency" cloud; below, "JWT," "2015," "Stateless," "Claims," "Self-Contained [tokens]" with an arrow icon.*

- **Why JWTs emerged:** by the **mid-2000s**, web applications had grown into globally distributed, stateful systems. Even though effective, this caused a bottleneck for two reasons:
  1. **Memory** — retaining session data for millions/billions of users became a large overhead for servers.
  2. **Replication** — in distributed architectures, synchronizing session data across servers/regions (which can be on opposite sides of the world) introduces **latency** and consistency challenges.
- Developers sought a solution to "offload state from the server while maintaining security and integrity" — this led to the birth of **JWT (JSON Web Token)**, formalized in **2015**, described as "a stateless mechanism for transferring claims... between different parties" (e.g. two systems). The key innovation: **self-contained tokens** — JWTs bundle user data (user ID, role) and a cryptographic signature into one **base64-encoded** token.

![jwt.io demo, 28:52](images/12_jwtio_demo.jpg)
*[28:52] Full-resolution screenshot of jwt.io showing an example token with Header `{"alg": "HS256", "typ": "JWT"}`, Payload `{"sub": "1234567890", "name": "John Doe", "iat": 1516239022}`, and the HMACSHA256 signature-verification formula, marked "Signature Verified."*

- **Anatomy of a JWT** (demonstrated live on jwt.io): a JWT has **three parts**:
  1. **Header** — metadata about the token itself, such as the **signing algorithm** (shown as `HS256` in the demo).
  2. **Payload** — the actual data. By convention: `sub` stores the **user ID** (from any context — your database, an auth provider, etc. — "this is just a storage mechanism"); `iat` stores when the JWT was **issued at**; optional fields can store the user's **name** and **role** (admin, member, editor, viewer, writer, etc.).
  3. **Signature** — verifies who issued the token and whether the data has been tampered with, using a **secret key** that only the issuer has. If anyone modifies the JWT, re-verifying it against the secret key fails validation, so — in the presenter's words — "that is not a JWT valid JWT anymore" (i.e. no longer a valid JWT). This is how identity is verified in a stateless manner, without any additional session lookup.

![JWT advantages: stateless/claims/self-contained, 32:16](images/13_jwt_advantages.jpg)
*[32:16] Whiteboard continuing the JWT diagram: "Claims," "Self-Contained," an "Unencoded = token/access" note, and a numbered list "1) Stateless = [](3)?, 2) Scalability:—".*

- **JWT advantages:**
  1. **Statelessness** — no server-side storage cost; verification happens purely by checking the signature with the secret key.
  2. **Scalability** — many modern servers use **microservice/distributed architectures**, where a cookie issued by one server can't be used by a server in another domain. JWTs let a client send the same token to different servers, all of which hold the shared secret key and can independently decode/verify the user's identity — so a server can be scaled to many instances without extra authentication coordination.

![Portability advantage + disadvantages (theft/no revocation), 33:30](images/14_jwt_portable_disadvantages.jpg)
*[33:30] Whiteboard: "JWT / Secret" oval, "3) Portable" with underlines pointing to "1) Theft" and a second oval (token remains valid/usable).*

  3. **Portability** — because of their lightweight, URL-friendly, base64-encoded string format, JWTs can be passed between systems, stored in cookies or (though discouraged) local storage, and sent as URL values.
- **JWT disadvantages:**
  1. **Token theft / impersonation** — since JWT is stateless, there's no stored mechanism to validate identity beyond the signature; "if someone has access to your JWT now they can impersonate as you" and act on your behalf, with **no mechanism to invalidate that token until it expires** — unless the server rotates its secret key, which logs out *every* user on the platform, "just because the server wanted to invalidate the token of one user."
  2. **Revocation** — if the server wants to revoke one user's access, it can't, because JWTs are stateless — "you have no way to track the status of a JWT token until they are expired."

![Hybrid approach: JWT + statelessness/statefulness combo, 36:54](images/15_jwt_hybrid.jpg)
*[36:54] Whiteboard: a "Hybrid" oval connected to "JWT" and a box icon, labeled "Stateless system."*

- **Hybrid approach** (a common mitigation for both disadvantages): the normal JWT flow — user logs in, server sends a JWT, client stores it and re-sends it (in an Authorization header, cookie, etc.) on every request, server verifies against its secret key — is augmented by maintaining a **blacklist of JWTs** in a persistent store (database or in-memory like Redis/Memcached). This lets the server temporarily block/revoke specific users (e.g. a hacked account) without changing the secret for everyone. The presenter flags the obvious tension this raises: *"the whole point of using JWT was the statelessness, and if you are doing a persistent storage lookup for checking the validity of the JWT, why not do the stateful approach in the first place... it is considered more secure."*
- **Practical advice:** "typically the advice is don't think about all these different authentication strategies and all — go with an auth provider." Named examples: **Auth0** ("ozero" in the ASR) and modern alternatives like **Clerk** — "that's their headache to worry about" all the algorithm/hash/salt tradeoffs. His recommendation: for a medium-to-large-complexity production system, use an external auth provider; if you're *learning* backend engineering, it's worth implementing your own auth to understand the tradeoffs first.

### 3.3 Cookies [38:26 – 41:10]

![Cookie mechanism diagram, 39:46](images/16_cookies.jpg)
*[39:46] Whiteboard: "3) Cookie" label, a server/cloud icon, an "eye" icon, and arrows showing data flowing back and forth between client and server.*

- **What a cookie is:** "some way of storing a piece of information" (any string/value) in a user's browser, set **from the server side**. Using the normal HTTP request workflow, a server can store information in the user's browser under certain conditions — importantly, **a cookie set by one server is only accessible to that server**; "a server cannot see other servers' cookies," which the presenter calls "a nice security feature offered by the browsers." A cookie set by a server will automatically be sent back to that same server on every subsequent request.
- **In the authentication workflow:** the client authenticates with username/password; if successful, the server sets a cookie containing an authorization token (which "looks something like" a JWT or a session ID, depending on implementation). On every subsequent request, the browser (Chrome, Firefox, "Papa" — almost certainly an ASR mis-hearing of **Opera** — whatever it is) sends that cookie back automatically, letting the server validate authenticity, identify, and authorize the user. Cookies are described as "a very nice way to automate the process of the server sending the token to the client and the client sending the token back to the server with every subsequent request."

This closes the "three major components of modern authentication."

---

## 4. Types of Authentication [41:10 – 79:10]

![Types-of-authentication list, 42:01](images/17_types_list.jpg)
*[42:01] Whiteboard: "Types" header, numbered list: "1) Stateful, 2) Stateless, 3) API key, 4) OAuth 2.0."*

The presenter names four major types of authentication used by backend engineers day-to-day: **stateful, stateless, API-key-based,** and **OAuth 2.0** based.

### 4.1 Stateful authentication [42:03 – 44:33]

![Stateful authentication flow diagram, 44:25](images/18_stateful_flow.jpg)
*[44:25] Whiteboard: client icon → server, "username/password" arrow, "Session ID → Redis," and "Session ID [in an] HttpOnly [cookie]" sent back, plus a subsequent-request check against Redis.*

Workflow (client = a browser, e.g. Chrome):
1. Client sends **username/password** (or email/password) to the server.
2. Server checks correctness/eligibility; if valid, it generates a **session ID**, bundles it with user data, and stores it in **Redis** (most common, for fast read/access time vs. traditional databases — though a database can also be used).
3. Server sends the session ID back to the client inside an **HTTP-only cookie** — meaning **JavaScript cannot access the cookie's value**.
4. Every subsequent request automatically carries this cookie; the server extracts the session ID, checks its existence/expiry and the associated user data in Redis, and can then identify/authorize the user.
- The session ID itself "can be any cryptographic random string" — or even a JWT — "depends on the implementation."

### 4.2 Stateless authentication [44:35 – 47:03]

![Stateless authentication flow diagram, 47:00](images/19_stateless_flow.jpg)
*[47:00] Whiteboard: client/server icons, "UsrId & pswrd (username/password)," a "Secret key" oval, "Authorization: <JWT>" header notation, and ovals for "JWT" / "UserId."*

Workflow:
1. Client sends username/email + password on login.
2. Server checks authenticity; if correct, it generates a **signed JWT** using its own **secret key** (which must be stored securely, since it's used to both sign and verify JWTs), embedding user info like **user ID** and **user role**.
3. Server sends the JWT back to the client.
4. On every subsequent request, the client sends the JWT back — by convention in a header called **Authorization** — and the server extracts and verifies it using the secret key, then identifies the user ID. On success, the request proceeds; on failure, the server throws an **unauthorized** or **forbidden** error (or whatever convention is used).
- Called "stateless" because, unlike stateful auth (which needs a database/Redis lookup), all needed user information "is stored in the token itself" — "a self-sustainable, self-containing token."

### 4.3 Stateful vs. stateless: pros, cons, and the hybrid approach [47:05 – 51:01]

**Stateful — pros:**
- **Centralized control** over all sessions, with real-time information on active sessions (since there's a persistent store to check).
- Easy to **revoke access** / log a user out, because the server holds the session.
- Well suited for applications with "modern traffic and strict session requirements." The presenter's opinion: *"most applications should go with a stateful authentication because of the secure nature and the convenience of revoking tokens... and having real-time information about all the users access."*

**Stateful — cons:**
- Limited scalability, and higher operational complexity in distributed systems (multiple servers/regions → latency issues).

**Stateless — pros (mirror of stateful's cons):**
- Scalability, no session-store dependency; ideal for **distributed architectures** and **mobile-friendly** applications (where cookies aren't a natural fit).

**Stateless — cons (mirror of stateful's pros):**
- **Token revocation is complex** — once a JWT is issued, there's no way to revoke it before expiry short of rotating the secret key (which logs out everyone) — a "serious inconvenience," e.g. if a user's account is compromised and they contact support wanting the session killed.

**Hybrid recommendation:** use **stateful authentication for the main web app** running in a browser, and **stateless (JWT) authentication for mobile apps or third-party/server-to-server integrations**, "to beat the cons of both the authentication methods."

### 4.4 API-key-based authentication [51:01 – 58:01]

![API key concept diagram, 53:39](images/20_apikey_concept.jpg)
*[53:39] Whiteboard: "API Key" label above a box → key-shaped icon → box diagram (client generating a key that grants access to a server).*

- **How it works:** on a platform's UI, the user clicks "generate an API key," receiving a **cryptographically random/safe string**. That string can then be used to gain **programmatic** access to the server behind that UI. Critically, the presenter frames the whole point of API keys as providing access "in a confined manner, in a permission based manner, in an expiry based manner" — i.e. a generated key comes with **its own set of permissions and its own expiry date**, not just raw access.
- **Worked example — ChatGPT:** the ChatGPT UI (typing into a search bar, getting a response) is served by "not one server, there are a lot of servers." **OpenAI** also exposes **API keys** so that people who don't want to use the ChatGPT UI — but want programmatic access to the underlying LLM (any model — GPT-4, GPT-3.5, etc.) — can build their own UI or call the model **from their own server** instead.
- **Advantages of API keys:**
  1. **Easy to generate** — a single click in the UI.
  2. **Ideal for machine-to-machine communication.**
- **Client-to-machine vs. machine-to-machine:** the presenter draws a clear distinction:
  - **Client-to-machine (human) interaction:** a human uses mouse/keyboard to interact visually with a UI, which sends programmatic requests to a server, which does business logic and returns a response the UI renders for the human to read.
  - **Machine-to-machine interaction:** e.g., *your own server* wants to use ChatGPT's capabilities — a user types a string into your UI and asks your server to "summarize this for me"; your server (no human/UI step here) uses an **API key** generated on ChatGPT's platform to call the ChatGPT server directly, identifies/authorizes itself via that key (including plan/quota information maintained server-side), gets the response, and relays it back to your own UI.

*(The presenter also sketches an abstract whiteboard scribble around 57:59 — two connected server boxes labeled "API" — while narrating the machine-to-machine example above; it is not included as a separate image here since it carries no legible text beyond the concept already described.)*

- Why API keys fit this case: stateful/stateless auth methods need **human/visual triggers** (a login form, typing credentials); machine-to-machine communication instead has "the machine" hold a secret key (saved in an environment variable or secure storage) and send it with every request "instead of doing all the username password token and all those workflows."

### 4.5 OAuth 2.0 and OpenID Connect [58:01 – 79:10]

- **Why OAuth was needed — the delegation problem:** as users accumulated more accounts/platforms, password reuse became common ("Security risk... reusing password was very common... a single breach compromised a lot of accounts"), and password fatigue set in ("this huge number of accounts to manage was very overwhelming for a single user"). This gave rise to the **delegation problem**: one website needing access to another website's resources on a user's behalf. Two concrete examples given:
  - A **travel app** (hotel/train booking) needing access to your **Gmail** to programmatically scan flight tickets.
  - A **social media app** (Facebook/Twitter/etc.) wanting to import **contacts** from another platform (another social network, or Google Contacts).
- **The naive (bad) solution — sharing passwords:** users initially just shared passwords between platforms to grant this kind of access. This was "disastrous": sharing a password means **full access to everything**, with **no way to limit permissions**, and it's **impossible to revoke access** without changing the password everywhere it was shared (since the same password was reused across platforms).

![Delegation problem + 2007 birth of OAuth, 63:19](images/21_oauth_delegation_2007.jpg)
*[63:19] Whiteboard: "Delegation Problem" title, "2007, OAuth," and "Open Auth[orization]" underneath.*

- **2007 — birth of OAuth:** engineers from companies like **Google** and **Twitter** worked on standardizing a way to share access *without* sharing passwords, using **tokens** instead of passwords. The key idea: a password grants **all** access, while a token grants **specific** access to a specific part of an account (e.g., a token that can only *read* your Google contacts, not delete or add to them).

![OAuth 1.0 components: resource owner, client, resource/auth server, 66:04](images/22_oauth1_components.jpg)
*[66:04] Whiteboard: "Token" oval, a person icon labeled "Resource Owner," "Client," "Auth[orization] server," "Res[ource] Server," plus small platform icons (e.g. Facebook/Google-style boxes).*

- **OAuth 1.0 components:**
  1. **Resource owner** — the user who owns the data (e.g., "you").
  2. **Client** — the app requesting access (e.g., Facebook, in the worked example).
  3. **Resource server** — where the data lives (e.g., your Google account).
  4. **Authorization server** — issues the token after authenticating the user.

![OAuth 1.0 flow diagram, 67:42](images/23_oauth1_flow.jpg)
*[67:42] Whiteboard: numbered flow "1) [client] → Auth Serv[er]," "2) [user grants permission]," "3) Token → [client accesses resource]."*

- **OAuth 1.0 flow:**
  1. The client (e.g. Facebook) redirects the user to the authorization server (e.g. Google).
  2. The user authenticates and **grants permission** ("click on yes I allow, and these are the permissions that I want to give").
  3. The authorization server sends a **token** to the client.
  4. The client uses the token to access the resource (e.g. your Google contacts) on the resource server — "without you sharing the password, with specific set of permissions."

![OAuth 2.0 flow types, 70:14](images/24_oauth2_flow_types.jpg)
*[70:14] Whiteboard: "1) Auth[orization] Cod[e] → Server[-side]," "2) Implici[t]," "3) Cli[ent] Cr[edentials] → [box] → [box]," "4) Device → Smart TV."*

- **OAuth 1.0's limitations → OAuth 2.0 (~2010):** OAuth 1.0 was "pretty revolutionary" but had two technical limitations: (1) it was **very complex for developers to implement**, and (2) it used **cryptographic signatures**, which were "very error prone." **OAuth 2.0** fixed these by introducing **bearer tokens** ("much more simpler... more vulnerable, but it made implementations more simple") and letting developers choose a **flow** based on app type:
  1. **Authorization code flow** — for server-side apps.
  2. **Implicit flow** — for browser-based apps; "now discouraged due to security risks."
  3. **Client credentials flow** — for machine-to-machine communication (no human/browser involvement).
  4. **Device code flow** — for input-limited devices, e.g. **Smart TV** authentication.
- **Important caveat:** "OAuth was great for authorization, but it did not solve the issue of authentication" — recall, authentication = identity ("who are you"), authorization = permissions ("what can you do"). OAuth solved delegation (authorization) but left the authentication gap open.

*(Around 71:14 the whiteboard briefly restates "OAuth = Authorized," "Authenticate = Who" — the same authentication-vs-authorization distinction from Section 1 — right next to the "2014 – OpenID Connect (OIDC)" label that introduces the next diagram; not captured as a separate image since it only repeats terminology already defined above.)*

![OIDC / ID token = JWT diagram, 72:26](images/25_oidc_idtoken.jpg)
*[72:26] Whiteboard: "OAuth 2.0 → ID token," and "JWT →" with fields for "User[Id]," "[Iss]uer."*

- **2014 — OpenID Connect (OIDC):** built on top of OAuth 2.0's security mechanisms specifically "to fill the gap of authentication." OIDC extends OAuth 2.0 by introducing the **ID token** — itself a **JWT** — carrying the user's ID, when they logged in (`iat`), and the **issuing authority** (who issued the token) — plus optionally the user's name and email.
- **"Sign in with Google / Facebook / Discord"** features use OIDC behind the scenes: they take your identity (email, profile picture, name, etc.) from the provider and either store it or use it directly to authenticate you, "without having its own authentication mechanisms."

![Full OIDC flow (sign-in-with-Google example), 75:36](images/26_oidc_flow.jpg)
*[75:36] Whiteboard: numbered flow "1) [client] → Auth[orization] Server, Auth Code, Id token, etc." and "2) A[uth] Cod[e] → access token," with a "note" annotation.*

- **Full OIDC flow (worked example — a note-taking app with "Sign in with Google"):**
  1. The client (note-taking app) redirects the user to the authorization server (Google's).
  2. The user logs in via **Google's** authorization server (not the client's), and grants the requested permissions (e.g. reading email, name, profile picture).
  3. The authorization server sends back an **authorization code** and (optionally, depending on the flow) an **ID token**.
  4. The client exchanges the authorization code with the resource server for an **access token** on the user's behalf (and an ID token, if not already received) — the ID token being a JWT carrying the user's ID, name, etc.
  5. Using the **access token**, the client (note-taking app) can act on the user's behalf on the resource server — e.g., pulling all the user's **Google Keep** notes, having been granted that specific permission during the authorization step.
- **Summary framing:** "you can imagine OAuth 2.0 and OpenID Connect together as security guards or key makers of the digital age" — ensuring no user or platform gets more access than it was explicitly granted, transforming the internet "from a password sharing chaos into a secure... modern interconnected system."

![Thumb rules for choosing an authentication type, 78:56](images/27_thumb_rules.jpg)
*[78:56] Whiteboard (clean summary, red ink): "Stateful → Web," "Stateless → APIs," "OAuth → Third party," "API key → Server to Server" (with the "Stateless – APIs" line circled for emphasis).*

- **Thumb rules for choosing an authentication type:**
  - **Stateful** authentication (session ID or JWT + persistent storage) → typical **web-app** authentication workflows, "which comprise pretty much a large portion of our SaaS based models."
  - **Stateless** authentication → APIs / scalable, distributed systems where tokens carry the user's info.
  - **OAuth** → third-party integrations and "login via external providers like Google, Facebook, Discord."
  - **API key** → server-to-server / machine-to-machine communication, or single-purpose client access to APIs.
  - In the presenter's experience, you'll use **stateful and stateless authentication most of the time** when building APIs.

---

## 5. Authorization and RBAC [79:10 – 87:44]

- **Recap of the core distinction:** authentication = **who** (identity); authorization = **what** (permissions/capabilities).

![Authorization intro + note-taking-app "dead zone" example, 81:51](images/28_authz_intro.jpg)
*[81:51] Whiteboard: "Authorization: Who / What?" title, plus a diagram — a person icon → a server box with notes icons, and a "Dead [Zone]" area.*

- **Why authorization is needed (worked example):** imagine a note-taking platform. A logged-in user can create/delete/update notes. Deleting a note is a **two-stage** process: it first moves into a "recycle bin or a trash can," where the user can either delete it permanently themselves, or — after **30 days** — it moves automatically into a *second*, distinct area the presenter calls the **"dead zone."** Critically, dead-zone notes are **not** permanently erased from the database — "it don't get permanently deleted from the database, they move into another zone." As the platform's creator, you want a separate **admin/Creator UI** to programmatically manage these still-existing dead-zone notes — a capability *not* granted to regular users.
- **The naive (bad) solution — a "god-mode" string:** one option is to invent a random secret string, send it with every API call, and have the server recognize "this is coming from the creator, give access to those special capabilities." Problems: (1) **security risk** — if this "god mode string" is intercepted, an attacker "can entirely clean the DB... mess with other users' data... a lot of disastrous things"; (2) it **doesn't scale** — granting the same special access to more trusted collaborators means either sharing that one string or minting more strings and adding server-side support for each, making the system "more complicated" and "more prone to security flaws."
- **Definition:** "providing specific permissions to specific users on a platform is basically called **authorization**" — not all users have the same level of access; some have more, some less, some an entirely different set of capabilities (relevant for multi-tenant / organization-based platforms too, where an admin assigns read/write vs. read-only permissions to different members).

![RBAC role/permission definitions, 85:46](images/29_rbac_roles.jpg)
*[85:46] Whiteboard: "RBAC → Role," with per-role permissions written out as "User – Re[a]d," "Admin – Re[a]d/Wri[te]," "Mod[erator] – Re[a]d/w[rite]" (the last line's ink is terser/harder to read than the other two, but matches the spoken permissions below), plus a "dead zone" callout.*

- **RBAC (Role-Based Access Control):** the standard modern solution. Different **roles** are assigned different sets of permissions: in the presenter's example, "a user role is only assigned read permission, admin role is assigned read and write permission, same way a moderator role is only assigned read and write permission" — i.e. user = read-only, while both admin and moderator = read/write in this particular example. Permissions can also be defined **per resource** — e.g., "notes" might grant users read/write/delete, while access to the "dead zone" notes is admin-only, and you can create fully custom roles too. "You can go as granular as you want using different roles and permissions."

![RBAC workflow with 403 Forbidden, 87:43](images/30_rbac_workflow.jpg)
*[87:43] Whiteboard: user/admin icons with a role assigned, feeding into a "Check" step, and a "Forbi[dden] 4[0]3" bubble.*

- **RBAC workflow:**
  1. A user registers/signs up, and the server assigns them a **role** (e.g. `user` or `admin`, depending on the use case).
  2. On subsequent requests, the user sends its token (session ID for stateful auth, or JWT for stateless auth); the server deduces the role either from the token directly, or via a database lookup.
  3. The role is attached early in the request cycle and passed to the next set of middlewares (middleware chains are said to be covered "in a future video").
  4. Downstream logic checks the role against the required permission for the requested action/resource — e.g., dead-zone notes require the `admin` role. If the role is insufficient, the server returns **403 Forbidden**, meaning "you don't have enough permission to perform this task or access this resource."

---

## 6. Security Considerations for Backend Engineers [87:44 – 95:57]

Two closing topics the presenter specifically flags as important: **error messages** during authentication, and **timing attacks**.

### 6.1 Generic error messages [87:47 – 90:29]

![Error-message guidance, 90:29](images/31_error_messages.jpg)
*[90:29] Whiteboard (clean, red ink): "1) Error message[s], 2) Timing Attacks," with the specific bad examples quoted below, and "auth[entication] fai[led]" circled as the recommended generic message.*

- **The problem:** during authentication, it's tempting to send specific, "helpful" error messages such as:
  - `"user not found"` — when the email doesn't exist in the database.
  - `"incorrect password"` — when the email was found but the password was wrong.
  - `"account locked due to too many failed attempts"` — after repeated invalid attempts.
  While these are helpful to legitimate users, they also **hand attackers information**: a `"user not found"` response tells the attacker the username doesn't exist (so they move on to try a different email from their target list); an `"incorrect password"` response confirms the username *is* valid, narrowing the attacker's job down to brute-forcing/dictionary-attacking just the password, thereby increasing "their attack surface... because they had some kind of confirmation."
- **The rule:** *"never send specific messages when it is about authentication... always keep any message related to authentication generic."* Recommended: a single generic message like `"authentication failed"` for all three cases above, regardless of which check actually failed — "so that the attacker is always confused... what is the next set of actions they should take to breach the system." This rule is specific to the authentication workflow; user-friendly error messages are fine elsewhere (validations, other APIs).

### 6.2 Timing attacks [90:29 – 95:57]

![Timing-attack lookup workflow, 92:38](images/32_timing_workflow.jpg)
*[92:38] Whiteboard: "2) Timing Attack," "fn [find] usr[user] → email/pas[sword]," "chec[k] loc[ked]," "hash," building out the step-by-step server check sequence.*

- **How the attack works:** a typical login checks credentials in **sequential steps**, each taking measurable time:
  1. **Find the user** (does the username/email exist?).
  2. **Check if the account is locked/suspended** (e.g. due to recent invalid attempts — servers may lock an account "for 2 minutes or 4 minutes or a day").
  3. **Compare the provided password against the stored hash** — since passwords are never stored in plain text, the server must **hash the provided password** (using the same algorithm/key) and compare it to the stored hash. Hashing "takes a little longer than doing the other operations."
- **The leak:** if the **username is invalid**, the process terminates at step 1 — fast response, `"user not found"` (conceptually). If the username **is valid but the password is wrong**, the process fails at step 3 — slower response, because of the extra hashing step. An attacker measuring these **response-time differences** (e.g. a consistent ~200ms delta) can determine *whether the username was correct* even without an explicit error-message leak, purely from timing — letting them decide whether to focus their attack on guessing usernames or passwords.

![Timing-attack mitigations (constant-time comparison, simulated delay), 95:55](images/33_timing_mitigation.jpg)
*[95:55] Whiteboard (final recap sketch, zoomed out): numbered annotations and circled "200" markers referencing the simulated-delay mitigation described below.*

- **Mitigations:**
  1. **Constant-time comparison functions** — "cryptographically secure constant time comparison functions for password hashes," which ensure execution time does not vary based on input similarity.
  2. **Simulated response delay** — deliberately add a fake delay (e.g. **~200 milliseconds**) so that even a fast failure (invalid username) takes as long as a slow failure (invalid password). Language-specific examples given: **`setTimeout`** in Node.js, or **`time.Sleep`** in Golang ("goang" in the ASR). This way, "the attackers cannot measure the timing differences between a username failing and a password failing, because you are simulating a fake delay."

**Closing line:** "with that, that's all about authentication and authorization that you should know as a backend engineer, and in the next video we will move on to validations and transformations."

---

## Key Takeaways

- **Authentication = who you are; authorization = what you can do.** Every mechanism in this video is really answering one of these two questions.
- Authentication's history is a progression through **three trust principles**: *something you possess* (wax seals) → *something you know* (pass phrases/passwords) → *something you have + something you know + something you are* (MFA, combining all three). Each principle shift was a response to a scaling or security failure of the previous one (village-elder trust doesn't scale; static passwords/seals get forged; single-factor passwords fall to brute force).
- **Sessions** trade simplicity for state: the server remembers you via a session ID (stored in Redis/DB, delivered via an HTTP-only cookie), but this doesn't scale cleanly across distributed servers/regions (memory overhead + replication latency).
- **JWTs** trade state for portability: a self-contained, signed token removes the server-side lookup, enabling stateless scalability and cross-service portability — at the cost of *no built-in revocation* short of a "hybrid" blacklist (which partially reintroduces statefulness) or accepting the tradeoff.
- **Stateful vs. stateless is a real architectural choice, not a technicality:** stateful (session-based) suits most web apps needing centralized control and easy revocation; stateless (JWT-based) suits distributed APIs, mobile clients, and third-party integrations. Many real systems use both in a hybrid split (stateful for the web app, stateless for mobile/third-party).
- **API keys exist for a fundamentally different use case** — machine-to-machine / server-to-server programmatic access — not for human login flows.
- **OAuth 2.0 solves delegation** (letting one platform act on a user's behalf on another platform) **without ever sharing a password**, using scoped tokens instead. **OpenID Connect (OIDC) adds the missing authentication layer on top of OAuth 2.0** via the ID token (a JWT), which is what powers "Sign in with Google/Facebook/Discord."
- **RBAC is the standard, scalable answer to authorization** — assign roles, assign permissions to roles (per-resource, as granular as needed), and reject unauthorized actions with **403 Forbidden**. Ad hoc "god-mode string" schemes don't scale and are a security liability.
- **Two easily-overlooked security details:** (1) always return **generic** authentication error messages (never reveal whether the *username* or the *password* was the point of failure), and (2) guard against **timing attacks** by equalizing response times (constant-time comparison, or a simulated fixed delay), since differing response times alone can leak the same information a verbose error message would.

---

*Method: local capture pipeline — `yt-dlp` (format 299, 1080p60) for the source video, YouTube storyboard sprite sheets + ink-mass/brightness analysis (`sprite_tools.py`) to segment the whiteboard "pages," and `frame_tools.py` (PyAV) to scan candidate windows and extract 33 native-resolution (1920×1080) frames. No presenter-occlusion compositing was needed — the presenter appears only as a small corner webcam picture-in-picture, never blocking the whiteboard canvas.*
