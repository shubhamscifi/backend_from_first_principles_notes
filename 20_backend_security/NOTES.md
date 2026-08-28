# 20. Backend Security: Everything You Need to Know

- **Channel:** Sriniously
- **Video:** [20. Backend Security: Everything You Need to Know](https://www.youtube.com/watch?v=xB1C1xZZW4k)
- **Uploaded:** 2025-12-14
- **Duration:** 10203s (~170 min / 2h50m)
- **Series:** "Backend from first principles" (video 20/25)

**Description (author-provided):**
> A comprehensive guide to backend security for engineers. Learn how attackers think and how to defend your applications.

Topics the author lists: SQL Injection & Command Injection; Password Storage (Hashing, Salting, Argon2); Session Management & JWT Security; Authentication & Authorization Vulnerabilities; Cross-Site Scripting (XSS); Rate Limiting & Security Misconfiguration.

**Resources linked in the description:**
- PortSwigger Web Security Academy — https://portswigger.net/web-security
- OWASP Top 10 — https://owasp.org/www-project-top-ten/
- OWASP Cheat Sheets — https://cheatsheetseries.owasp.org/
- Discord community — https://discord.gg/NXuybNcvVH

**Format:** the presenter draws on a full-screen **Excalidraw** whiteboard (colored-ink diagrams on a dark canvas), periodically cutting to a live demo in **TablePlus** (a GUI client for a local Postgres database, used for the SQL-injection demo), **jwt.io** (the JWT debugger, used for the JWT structure and tampering demo), a **React documentation** page (for the `dangerouslySetInnerHTML` XSS discussion), and, near the end, the live **PortSwigger Web Security Academy** and **OWASP Cheat Sheet Series** websites. A small rectangular webcam of the presenter floats in a corner of the whiteboard; it does not occlude the ink in this video, so no de-occlusion compositing was needed.

**Note on the video's own timestamps vs. this document:** the uploader's description lists chapter timestamps (reproduced below), but for roughly the back two-thirds of the video the actual on-screen topic starts noticeably later than the listed chapter time (e.g. the description lists "Session Management" at 1:07:17, but the transcript and whiteboard show password-storage content — rainbow tables, salting, brute-forcing — continuing until 79:38, with sessions only starting then; "Rate Limiting" is listed at 1:32:41, but the dedicated rate-limiting explanation is at 106:25). This document's section headers use the **actual** content boundaries verified against the transcript and the whiteboard, not the raw description timestamps. The uploader's original list, for reference:

```
0:00 Introduction to Security
4:36 Injection Attacks Overview
7:55 SQL Injection Deep Dive
29:27 Parameterized Queries (Prevention)
39:43 Command Injection
45:25 Authentication Security & Password Storage
1:07:17 Session Management & Cookie Security
1:24:02 JWT & Stateless Authentication
1:32:41 Rate Limiting Strategies
1:37:31 Authorization Vulnerabilities (BOLA/BFLA)
2:17:21 Cross-Site Scripting (XSS)
2:28:32 CSRF Overview
2:33:19 Security Misconfiguration
2:39:08 Security Mindset & Resources
```

**Transcript ASR quirks** (auto-captions; noted once here rather than repeatedly "corrected" inline — quotes below reproduce the transcript verbatim, garbled words included, except where paraphrased instead of quoted): "skill injection" / "excss" / "accesss" = SQL injection / XSS / access; "brypt" / "decrypt" (as a noun) = bcrypt; "argu ID" / "argon do id" = Argon2id; "radius" = Redis; "posgress" = Postgres; "fmmppg" / "mpg" = ffmpeg; "coarse" / "course" (as a header mechanism) = CORS; "SP" = CSP; "bang.com" = bank.com; "DFL" = BFLA; "uid" = UUID; "OM" / "OMS" = ORM / ORMs; "O provider" / "O flow" = auth provider / OAuth flow; "port sugar academy" / "BSU" = PortSwigger Academy / Burp Suite; "OASP" = OWASP; "SSHA 256" = SHA-256; "ollated bills" = bloated bills; "wagon" = org (unclear).

---

## 1. Introduction [0:00 – 7:55]

The video opens on a blank dark canvas with the word "Security" written in pink, underlined twice, held on screen while the presenter frames the talk's scope.

### 1.1 Scoping "security" to backend engineering

He opens by stating that "security of an application, and in our context security of a backend application, is one of the most important things that you as an engineer should be aware of," warning that neglecting it "has a lot of destructive effects on your application" — "destructive financially and when it comes to your business... your resources and in turn everything boils down to money and finance."

He then explicitly scopes the term "security," noting it "itself is a huge domain" that spans several distinct contexts, only one of which this video covers:
- **Browser security** — "HTML and your cookies, local storage, all these different components where vulnerabilities can arise."
- **Network security** — "the transition layer with the HTTP, HTTPS and your encryption, compression."
- **Server security** — the security of "the operating system in itself" that a backend process runs inside, as distinct from the backend's own code.
- **Backend security** (this video's actual scope) — "all the vulnerabilities that can arise because of our app, because of the code that we have written in our back end."

"If you start to... discuss security in all these context[s], it quickly goes out of the scope" — so the video deliberately limits itself to backend-code vulnerabilities. He also frames expectations: the goal is not to teach "all the different fancy security techniques in one video" (since "no application can ever be truly secure" as languages, libraries, and technology keep evolving), but — echoing the same goal stated in his separate authentication/authorization video — "to make you paranoid about your application... and give you a mindset to always keep security in the back of your head."

### 1.2 The attacker's mental model: hunting for assumptions

Rather than presenting "a fixed list of very abstract vulnerabilities," the video is structured around learning to "think like an attacker." His framing: attackers "don't really care about the framework, the library, the programming language that you have written. They only care about this one question... **where did the developer make an assumption?**" Every vulnerability in the video "comes down to that single thing" — a developer assumption. He lists concrete examples of the assumptions developers routinely make:
- that user/front-end input "would be clean";
- that "the user was who they said they were";
- that a request received on the backend "was coming from their front end";
- that "no one would open the network tab" and inspect network calls;
- that "no one will try to modify the parameters."

These assumptions "feel reasonable when you are building under deadline" (especially at startups shipping fast), because developers default to reasoning about the **happy path** — but "attackers... try to poke at every single boundary... try to guess every one of your assumptions." He promises this yields a mental model that's language/framework-agnostic — explicitly naming **Go, Python, Node.js, and Rust** as examples where the same question ("what could go wrong here in terms of security") applies regardless of stack.

![Title card](images/01_intro_title.jpg)
*[0:30] The opening title card: "Security" written in pink ink on the blank dark canvas.*

### Key takeaways
- "Security" is scoped deliberately in this video to **backend security** (vulnerabilities in your own application code) — explicitly distinguished from browser security, network security, and server/OS security, each called out as its own (out-of-scope-here) domain.
- The goal is not a checklist of "fancy techniques" but a paranoid, security-first mindset, since no application is ever truly secure as technology evolves.
- The organizing question behind every vulnerability in the video: **where did the developer make an assumption?** (that input is clean, that a claimed identity is real, that a request truly comes from your own front end, that no one inspects the network tab or tampers with parameters.) This framing is explicitly language/framework-agnostic (Go, Python, Node.js, Rust all named as examples).
- The whole video is also organized around a second, related idea (introduced in the next section): security vulnerabilities arise when untrusted data crosses a trust/language boundary and gets treated as code.

---

## 2. Injection Attacks: The Root Cause [7:55 – 11:38]

The presenter introduces injection attacks: "injection attacks... have been around for decades now... and they all share the same root cause." The foundational idea: **"your application speaks multiple languages."**

He draws a diagram: the backend **App** sits in the middle; on one side is the **Database** (speaking **SQL**); on another side is the **Browser** (the app sends **HTML**, **CSS**, **JavaScript**); on a third side is the **Operating System** (the app speaks **shell/shell script** when it needs to make system calls, e.g. opening a file). A **Server** box and a **User** (via the browser) are also drawn, with the user's side using "HTML, JavaScript and CSS" since users interact through browsers.

Each of these languages "have their own grammar and their own set of special characters, their own way of separating commands from data. And this is where most of the vulnerabilities come from." The mechanism: "Whenever a user speaking one language tries to cross the boundary of another language... in those cases mostly vulnerabilities appear," citing **SQL injection** and **XSS** as examples of a user crossing from one language's boundary into another's, where user input "can mean some kind of special command, some kind of special character in the other language."

![Multi-language boundary diagram](images/02_language_boundaries.jpg)
*[11:28] The completed diagram: App at the center connected to Database (SQL), Browser (HTML/CSS/JS via a "Step" label), and Operating System (OS), with a Server box and a user/attacker stick figure — illustrating that the backend "speaks" several languages across several trust boundaries.*

### Key takeaways
- A backend simultaneously speaks SQL (to its database), HTML/CSS/JS (to browsers), and shell (to the OS) — each with its own special characters and grammar.
- Injection vulnerabilities are born when user input, written in one language's grammar, crosses into another language's execution context and its special characters are misinterpreted as control syntax rather than data.

---

## 3. SQL Injection Deep Dive [11:38 – 29:26]

### 3.1 Setup: the login query

The presenter sets up "a simple login page" with an email field and password field, front end talking to a **Server**, which talks to a **DB**. The user enters email/password; the server "makes a request to your database to find if the user exists... and it checks whether the password is matching or not."

The example SQL query built by string concatenation:
```
SELECT * FROM users WHERE email = '<user input>'
```
He stresses the risk is specifically when "the developer... is building this query by concatenating strings... taking the query template and just dropping the user input here inside the query."

### 3.2 The happy path

A benign user, "Alice atgmail.com" (alice@gmail.com), submits their email; it's substituted into the template, the database finds the row, login succeeds. "That is our happy path. Everything works perfect."

### 3.3 The attack: `' OR '1'='1'--`

The attacker types into the email field: a single quote, then `or`, a space, a single quote, `1`, a single quote, `=`, a single quote, `1`, a single quote, then `--` (two hyphens). I.e. the payload `' OR '1'='1'--`.

![SQL injection concept + login example diagrams](images/03_sqli_concept_diagram.jpg)
*[13:38] The green whiteboard diagram of the basic SQL-injection concept: a client box, an arrow into a server, an arrow into a DB cylinder, with the query template written below.*

The presenter moves to a live **TablePlus** DB-explorer demo to make the substitution concrete:
- **Happy-path query after substitution:** `SELECT * FROM users WHERE email = 'alice@gmail.com'`
- He creates a table: `CREATE TABLE users (name text, email text);` then inserts two rows: `INSERT INTO users (name, email) VALUES ('Alice', 'alice@gmail.com'), ('Bob', 'bob@gmail.com');`
- Running the happy-path query returns exactly Alice's row.

![Login example + OR 1=1 payload diagrams](images/04_login_example_diagram.jpg)
*[14:30] Whiteboard: an email icon → "alice@gmail.com / password" (drawn with a placeholder ellipsis) → arrow to a document icon, illustrating the login-form-to-query flow before the malicious payload is introduced.*

![The classic ' OR '1'='1'-- payload circled](images/05_or1eq1_payload.jpg)
*[15:08] The payload `' OR '1'='1'--` circled in green ink with an arrow to the document/result icon — the diagram version of the attack string before it is demonstrated live in TablePlus.*

**Malicious query after substitution:** `SELECT * FROM users WHERE email = '' OR '1'='1'--'`

Running it in TablePlus returns **both** Alice's and Bob's rows, "even though the user did not pass any email."

![TablePlus: happy-path query result](images/06_tableplus_happy_path.jpg)
*[18:16] TablePlus showing both the happy-path query (`email = 'alice@gmail.com'`, highlighted) and the not-yet-run malicious query (line 5) side by side, with the happy path's one-row result — Alice — displayed below.*

**Why it works, step by step (his explanation):**
1. The query template is `SELECT * FROM users WHERE email = '` + `<input>` + `'`.
2. The input's first character is a single quote, which **closes** the template's opening quote early. Now the statement so far reads `SELECT * FROM users WHERE email = ''` — a complete clause checking for an empty-string email.
3. What follows is `OR '1'='1'`. Since `'1'='1'` (string `"1"` equals string `"1"`) is always true, and it's OR'd with the (false) empty-email check, the whole WHERE clause becomes true.
4. The trailing `--` is a SQL comment marker; it comments out the final stray quote that the template would otherwise have appended, avoiding a syntax error.
5. Net effect: the WHERE clause is always true, so the query effectively becomes `SELECT * FROM users` — every row is returned.

The presenter demonstrates this collapse live: pasting `' OR '1'='1'--` in, then progressively simplifying — showing that since the left side of OR is guaranteed false and doesn't matter, "we can just go ahead and remove this part," reducing the executed query down to `SELECT * FROM users`, which "returns all the users from our database."

![TablePlus: injection returns every row](images/07_tableplus_injection_dump.jpg)
*[22:05] TablePlus (zoomed to a larger font, as the presenter adjusts mid-demo) after running the malicious query — both Alice's and Bob's rows are returned ("2 rows") even though no valid email was supplied, demonstrating the authentication-bypass / full-table-dump result of the payload.*

He notes real production `users` tables usually contain far more than name/email — "fields like hashed passwords, addresses, phone numbers" — so a real-world equivalent leaks much more.

### 3.4 Escalating the attack: DROP TABLE

Instead of `OR '1'='1'--`, an attacker could submit: `'; DROP TABLE users;--`. Substituted into the template, the resulting statement first satisfies (falsely) `email = ''`, then a semicolon starts a **second statement**, `DROP TABLE users`, then `--` comments out anything after.

![TablePlus: DROP TABLE users attempt](images/08_tableplus_drop_table.jpg)
*[26:15] TablePlus with the `'; DROP TABLE users;--` payload substituted into the query (line 5) — the second, destructive statement appended right after the semicolon that closes the harmless first clause.*

Run live, this returned a successful empty-result response, **but the users table was not actually deleted** — "the reason it did not run was because we pasted this inside our DB explorer, which is TablePlus... whatever driver, since it's proprietary we do not know exactly what database driver they use for Postgres, but most of the modern drivers... have all these safety mechanisms so that they by default block these back-to-back SQL statements." Only the first statement executes. He cautions that "if you're using some older version of a database driver... this statement will actually work and your users table will get deleted."

He extends the threat model beyond DROP TABLE: attackers with "the correct set of skills and intentions" can use `UNION` statements to pull data out of other tables (e.g. payment information), use database-specific functions to read files off the server's filesystem, and in some configurations execute OS commands via the database — "there is a lot of attack surface here."

### 3.5 Restating the root cause

Returning to the language-boundary framing: in SQL, the single quote demarcates a string, the semicolon separates statements, and `--` starts a comment — all special characters with defined meaning. Keywords like `or`, `drop`, `where` also carry meaning. "When we concatenate our SQL string... with whatever [is] coming directly from user input... we are trusting that the input does not contain any of these special characters — which is of course asking for a lot and it is an impossible situation," even for a non-malicious ("clueless") user who might accidentally type such characters.

### Key takeaways
- SQL injection happens when user input is string-concatenated into a query template, letting the user's special characters (`'`, `;`, `--`) escape the "data" slot and become part of the query's "code."
- The `' OR '1'='1'--` payload works by closing the template's quote early, OR-ing in an always-true condition, and commenting out the trailing syntax — collapsing the WHERE clause to `true` and dumping the whole table.
- `'; DROP TABLE users;--` demonstrates that a single injected string can append an entirely separate destructive statement; many modern DB drivers block multi-statement execution by default, but older/less safe drivers will run it.
- Beyond auth bypass and DROP TABLE, SQL injection can enable `UNION`-based data exfiltration from other tables, file reads via DB-specific functions, and in some configs OS command execution.
- Least-privilege DB credentials matter too: connection users used for day-to-day CRUD should only have DML permissions (INSERT/UPDATE/DELETE), not DDL permissions (which can ALTER or DROP tables).

---

## 4. Parameterized Queries (Prevention) [29:26 – 39:43]

Framing: "This part that we treated as data and this part which was supposed to be code... due to the overlapping meanings of special characters, this thing also became a part of our code which was supposed to be our data... it all boils down to this confusion between code or data."

**The fix: parameterized queries**, also called **prepared statements**. Instead of concatenating strings, the query template uses a placeholder:

```
statement = "SELECT * FROM users WHERE email = $1"
db.query(statement, [userInput])
```

![Parameterized-query setup on the whiteboard](images/09_param_query_setup.jpg)
*[31:06] The whiteboard mid-build: the "parameterized queries" heading, the `$1`-placeholder query string, and a variable `statement` being introduced.*

He explains the split explicitly: the **first argument** passed to the driver's query/execute function is the statement — "no user data whatsoever," containing only the table, conditions, and operation; the **second argument** is the actual values — "we call these parameters because parameters in the programming language jargon means a slot where eventually data will be pushed in." At execution time the database receives *both* pieces separately and substitutes the value into the `$1` slot itself.

Walking the malicious input back through this scheme: even if the attacker supplies the exact same string `' OR '1'='1'--` as the value bound to `$1`, the database "does not try to confuse between code and data... it does not treat it as an actual single quote which is going to merge with the existing single quote." The whole malicious string is treated purely as a literal value being searched for as an email — "this whole thing is now just a garbage string," matching no row, and "it will not be able to harm our database in any way possible."

![Completed parameterized-query diagram with malicious-input walkthrough](images/10_param_query_full.jpg)
*[39:05] The completed diagram: the parameterized statement, the params array, and (in orange) the malicious payload shown flowing into the placeholder as inert literal data rather than executable SQL.*

He adds two caveats:
1. This malicious string "should not have reached up to this point" in a well-built system — a validation layer should reject non-email-shaped strings before they ever reach the query. But even if validation is weak, parameterization still protects the query.
2. **Every modern database driver, in every language, supports parameterized queries, and every ORM uses them by default.** "The only way to be vulnerable is to deliberately... bypass all this safety by building raw strings by yourself which does not even make sense."

**NoSQL is not exempt.** He addresses a common misconception: "some of you might be thinking I use MongoDB or any other kind of NoSQL... and since I don't write SQL I am safe." Not true — MongoDB queries are JSON-like objects, and those objects "can also contain operators" (not-equal, greater-than, exists, etc.), specified as nested objects with keys starting with `$`. If an attacker can control not just the *value* but the *structure* of the query object (e.g. by passing raw JSON straight from a request body into a query), they can inject these operators. He adds dryly that "if you use MongoDB or NoSQL database in the first place, then you have bigger concerns than worrying about security" (a joking aside, not literal advice).

### Key takeaways
- Parameterized queries (prepared statements) separate the query template ("code") from user-supplied values ("data") into two distinct arguments passed to the driver, instead of building one concatenated string.
- Because the database receives the value out-of-band from the statement, special characters inside it (quotes, semicolons, dashes) can never be reinterpreted as SQL syntax — they're always literal data.
- Every modern DB driver and every ORM defaults to parameterized queries; being vulnerable requires deliberately opting out by hand-building raw query strings.
- NoSQL/document databases (e.g. MongoDB) are not immune: letting user input control the *shape* of a query object (not just a value) can inject operators like `$ne`/`$gt`/`$exists`.
- Validation is still a first line of defense (reject malformed input before it reaches the query layer), but parameterization is what actually neutralizes injection even if validation is imperfect.

---

## 5. Command Injection [39:43 – 48:22]

Command injection is framed as structurally identical to SQL injection, but the target is the **operating system** instead of the database: "you have a operating system command... and instead of an SQL string you have a operating system command... can be a system command or... some CLI program that you call."

**Worked example:** a web service lets users upload an image; the backend processes it (compress or resize) by shelling out to **ffmpeg**, a "very popular tool for any kind of image or video processing." The backend builds a command like:

```
ffmpeg -h <height> -w <width> -o <output-filename>
```

where the **output filename** is taken from user input. Under a genuine request this resolves to something like `ffmpeg -h 120 -w 220 -o output.jpg` and runs fine.

But if the user-supplied filename is instead `output.jpg; rm -rf /`, the constructed command becomes:
```
ffmpeg -h 120 -w 220 -o output.jpg; rm -rf /
```
The shell treats the semicolon as a command separator, so once ffmpeg's invocation ends, `rm -rf /` executes as a second, independent command — "we all know the destructive effects of `rm -rf /`, which is deleting your whole root folder."

![Command-injection ffmpeg example, complete](images/11_command_injection_ffmpeg.jpg)
*[44:55] The whiteboard's final state: `ffmpeg -h 1:0 -w 720` circled, arrow to `-o; rm -rf` circled in pink — the constructed shell command with the injected `; rm -rf` payload appended after the legitimate ffmpeg invocation.*

He notes attackers "can also get creative" using **pipes** to redirect output into a more destructive command, or **ampersands** to run a command in the background "which might work as a spyware in your system" — and that every shell (zsh, fish, bash, ...) has its own special characters and escape sequences that a skilled attacker can research.

**The fix mirrors SQL's:** "separate the command from its arguments." Languages that let you interact with the OS (Node.js, Go, Python, etc.) provide functions that take the command as one parameter and its arguments as a separate array/parameter, passing them "directly to the process without them going through your shell interpreter" — so a malicious argument like `output.jpg; rm -rf /` is passed to the process as one literal filename string, never reaching a shell that would parse the semicolon as a separator.

**Summarizing the mental model for all injection attacks** (his closing statement for this section): whenever user input travels from the browser into "another system" (SQL, NoSQL, shell commands, HTML, LDAP, XML, or anything else), it must be treated purely as data, never as something that can be executed or interpreted — achieved via APIs/functions/methodologies that separate structure from data (parameterized queries for SQL; argument arrays for shell commands). "Something that you should never do is doing all these kinds of dangerous or sensitive operations using string concatenations or using template strings by mixing user input with the control syntax."

### Key takeaways
- Command injection is SQL injection's OS-level sibling: a CLI invocation is built by concatenating user input (e.g. a filename) into a shell command string.
- A payload like `; rm -rf /` (semicolon = command separator in shells) appends and executes an entirely separate, attacker-chosen command after the legitimate one.
- Attackers can also use pipes (redirect output to another command) or ampersands (background/"spyware"-style execution); every shell has its own special-character set to research.
- The fix: use language/OS APIs that accept the command and its arguments as **separate parameters** (not one concatenated string), so the arguments are passed directly to the process rather than through a shell interpreter that could reparse special characters.
- General mental model for all injection classes: user input crossing into any other system's language (SQL, shell, HTML, NoSQL, LDAP, XML, ...) must always be treated as data, never as executable syntax.

---

## 6. Authentication: Should You Build Your Own? [48:22 – 58:00]

Transitioning to authentication, the presenter notes this video revisits ground from "the authentication authorization video" already in the series, but "by keeping vulnerabilities in our mind, by thinking about where the weaknesses might be, where people usually mess up." Definition given: authentication is "the process of verifying the identity of your user, to finding out which row exactly in your database, in the users table, associates with this user who is trying to currently access your system." Getting it wrong lets an attacker "impersonate your users... access their private data... take actions on their behalf and... steal their money."

**Core advice: use a managed auth provider if you can afford it**, rather than building the full authentication/authorization flow yourself. He's careful to clarify this isn't about "avoiding implementing your own cryptography algorithms" — a simple JWT-sign/verify/cookie flow is fine to build ("there are LLMs that can definitely implement them for you") and "there is not a lot of difficulties or weaknesses when it comes to security in that flow." The complexity he's warning about is the **full production auth flow**, which involves:
- **Stateful authentication**: tracking every device a user is logged into, with the ability to revoke sessions per-device or all-at-once — requiring a database or cache (Redis) for session storage, decisions about where to store permissions, timeout handling, and revocation logic across cache and DB.
- **Social/OAuth logins** ("sign in with Google," "sign in with GitHub, sign in with Twitter") — implemented in both frontend (redirect UX) and backend.
- **Identity linking**: a user who signs up with email+password and later uses "sign in with Google" with the *same* email must be recognized as the same account, not a new one — "your O system should be capable enough that it can connect your email credential flow with your O flow."

Given all this, "the argument always comes down to this: use a [auth/OAuth] provider. They take care of all these things." He names **Clerk** as an example of a modern provider that also handles "arbback [RBAC] permissions" and other advanced security features, and argues the tradeoff is worth it even beyond security: it saves developer time, and a provider's dedicated security team "thinks about security 24/7" and reacts to new attack techniques faster than a solo team could. He suggests migrating off a provider only once usage grows large enough that the provider's bill (he cites a threshold of "$10,000 or $20,000") is justified by having "the revenue... the developer bandwidth and priority" to build it in-house. His closing point: even if you do use a provider, "you still need to understand how authentication works... what can go wrong and how to integrate it securely" — which is why the rest of this section covers the underlying vulnerabilities anyway.

![Why use an auth provider — mindmap](images/12_auth_provider_mindmap.jpg)
*[56:13] Whiteboard mindmap: circled "Time [saved]," an OAuth/provider icon, "email/password" and "OAuth" ovals, all pointing to "Auth provider" at the center — summarizing the reasons to prefer a managed provider over building auth in-house.*

### Key takeaways
- Authentication = verifying which user (which row in the users table) is making the current request.
- A simple JWT sign/verify/cookie flow is fine to hand-build; the expensive, error-prone part is the *full production* flow: stateful session tracking/revocation, OAuth/social login (with account linking), permission storage, and timeout handling.
- Using a managed auth provider (e.g. Clerk) trades a subscription cost for developer time saved and a dedicated security team; migrate to your own implementation only once usage/revenue justifies the provider's bill.
- Even when using a provider, engineers still need to understand the underlying mechanics to configure and integrate it securely — which motivates the rest of this section.

---

## 7. Password Storage: Plaintext, Hashing, and the One-Way Property [58:00 – 67:00]

### 7.1 The naive approach: plaintext

Setup: a user signs up with an email and password; "what do you do with it on the backend? How do you store it so that you can verify it later when they log in?" The naive approach: a `text` column storing the password exactly as submitted (e.g. `12345`), matched directly against future login attempts.

**Why this fails:** "databases get breached every single day... it happens to companies of all sizes... breaches happen for a lot of reasons" — an insider taking revenge, a breached third-party service, etc. If passwords are stored in plaintext, a breach exposes every password directly. Worse, "more than 70% of the users... use their same passwords in multiple sites," so a leaked plaintext password lets an attacker try it across "payment related sites... e-commerce sites... social media sites" with "a huge probability they will be able to match one of those sites." Separately, even absent a breach, plaintext storage means every developer and DB administrator with database access can see every user's password — "you're basically trusting every employee, every contractor, freelancer... with all your users' credentials."

![Naive plaintext storage + cross-site breach diagram](images/13_plaintext_password_breach.jpg)
*[60:03] Whiteboard: the naive person→email/password→DB flow, with "12345" repeated across multiple linked user/site circles — illustrating how one leaked plaintext password can cascade across sites where the user reused it.*

### 7.2 Hashing

"That's why people have come up with hashing." A hashing function is defined by three properties (his list):
1. **Any input, any length** — "it can take any kind of string... of any length."
2. **Fixed-length output, deterministic** — "for the same input... it always has to return the same output of the same length... it cannot be a random function."
3. **One-way** — "we should not be able to get the input from the output... it should be mathematically impossible... using the computing capability that we have at the moment."

![Plaintext password circled, "Hashing" introduced](images/14_hashing_intro.jpg)
*[62:30] Whiteboard: "Plain text 12345" circled in pink beneath the earlier person→document diagram, right as the "Hashing" heading is introduced as the alternative.*

Given these properties, hashing is "a very good candidate for us to store our password in a database." Instead of storing `12345` directly, the server computes `hash(password)` (his example names **bcrypt** — "a very popular hashing library" — as the function used) and stores only the resulting hash string. On login, the server re-hashes the submitted password and compares the two hash strings rather than the raw passwords.

![Hashing function box diagram](images/15_hash_function_diagram.jpg)
*[64:23] Whiteboard: input "123abc@srsh" flowing through an orange "Hashing function" box, producing a fixed-length output "a273!... 27..".*

If the database is breached under this scheme, "the attacker gets access to all the password hashes... not the actual password," and because hashing is one-way, "the user's identity is safe... the password is never exposed... under no circumstance" (given current computing power).

![One-way hash / lock analogy, with a live bcrypt hash](images/16_oneway_hash_analogy.jpg)
*[65:52] Whiteboard: "12345" circled with an arrow down into a door/lock icon (illustrating the one-way property), alongside a real generated bcrypt hash string (`$2y$10$hRvoBE4dwEEL7soDADTfw...`) copied from a live "Bcrypt Hash Generator" tool tab.*

### Key takeaways
- Storing passwords in plaintext is unsafe both against breaches (every password leaks directly, and 70%+ password reuse across sites turns one breach into many account takeovers) and against insider risk (anyone with DB access can read every password).
- A hashing function must accept any-length input, always return the same fixed-length output for the same input, and be one-way (computationally infeasible to invert).
- Passwords should be stored as `hash(password)` (e.g. via bcrypt) rather than the raw string; login compares hash-to-hash. A DB breach under hashing exposes only hashes, not passwords.

---

## 8. Rainbow Tables and Salting [67:00 – 75:02]

### 8.1 Rainbow tables defeat plain hashing

Hashing alone is not sufficient, because attackers "have built a huge storage of precomputed hashes" — a **rainbow table**: "basically a table with common passwords and their hashes," e.g. mapping `12345` and `password` (common real-world passwords) to their hash under a known, popular hashing algorithm. If a breach exposes a database of hashed-only passwords, the attacker runs a rainbow-table lookup against the leaked hashes; "there is a huge probability that some percentage of your users are using commonly used passwords," producing exact hash matches and thus recovering those users' plaintext passwords — "you're still not safe even if you just use hashing."

![Rainbow table diagram](images/17_rainbow_table.jpg)
*[69:02] Whiteboard: a real generated hash string at top, and a two-column table mapping the common passwords "12345" / "password" to their corresponding hashes ("abc34$...") — the rainbow-table concept.*

### 8.2 Salting

**Salting** fixes the "sameness" problem that makes rainbow tables work: "for each input of a commonly used password... [we get] the same hash... as long as you are using the same hashing function... in order to prevent that sameness... we have come up with salting." A **salt** is a random string, unique per user, generated "from a cryptographically [pseudo-]random generated function" (he names **OpenSSL** as one popular source of such functions). The salt is concatenated with the password before hashing, and stored alongside the hash and email in the user's row.

![Salting diagram](images/18_salting_diagram.jpg)
*[72:32] Whiteboard: `a@mail.com / 12345` flowing through "hash" with "Argon2id" labeled, plus a separate "hash + salt" branch — illustrating salt being mixed into the password before hashing.*

With salting, even if two different users both pick the password `12345`, their stored hashes differ (because each user's salt differs), so a rainbow table — a fixed table of password→hash for *no salt* — "will find zero results" against a salted, breached database: "there is no way these two are ever going to match."

![Hash+salt uniqueness table](images/19_hashsalt_uniqueness_table.jpg)
*[74:51] Whiteboard: a grid comparing "Hashed | Salt" columns for two instances of the same password value ("12345" / "12145"), circled to show the resulting hashes differ once the (different) salts are mixed in.*

**Naming note:** He mentions **bcrypt** has long been "the default hashing algorithm for pretty much all the web apps on the internet," but says **Argon2id** "has recently been the industry standard for the most secure and most performant hashing algorithm." He recommends **Lucia** (a browser tab titled "Lucia" is visible open alongside the Excalidraw tab during this segment) as "one of the good [resources] for reading about authentication... good primitives and very well-written documentation," clarifying Lucia itself "is no longer an authentication library" but rather guidance for implementing your own auth using best practices.

### Key takeaways
- Plain hashing is defeated by rainbow tables: precomputed password→hash lookup tables for common passwords, built because identical inputs always hash identically.
- Salting adds a unique, cryptographically random per-user string, concatenated with the password before hashing, so identical passwords across users (or across a rainbow table) produce different stored hashes.
- A salted, breached password database returns zero matches against a rainbow table built for unsalted hashes.
- bcrypt has historically been the default password-hashing algorithm; **Argon2id** is now the current industry-recommended standard. **Lucia** is recommended as a documentation/guidance resource (no longer a library) for implementing auth correctly.

---

## 9. Brute Force and Slow Hashing Algorithms [75:02 – 79:38]

Even hashing + salting isn't the end of the story: **offline brute-forcing**. Modern GPUs "are very good at computing hashes" — "a single GPU can compute billions of SHA-256 hashes per second." Given a breached, salted database, an attacker can still, per user, take that user's known salt and try common passwords one-by-one, hashing each candidate with that salt and comparing to the breached hash — and "with their capability of billions of attempts per second, they can even try every password up to eight characters... within a matter of days."

**The fix: don't use fast, general-purpose hash functions (SHA-256, MD5) for passwords.** Those are appropriate for file-integrity checks, not password storage, precisely because they're fast. Instead, use **slow hashing functions purpose-built for passwords** — he names **bcrypt**, **scrypt**, and **Argon2id** — which expose a **cost factor** (also called work factor) controlling how slow the hash computation deliberately is, tuned to the system's available latency/compute budget.

![Slow hash algorithms vs general-purpose hashes](images/20_slow_hash_algorithms.jpg)
*[77:31] Whiteboard: "SHA-256" and "MD5" (general-purpose, fast) with an arrow to a circled group of "bcrypt," "scrypt," and "Argon2id" (slow, purpose-built for password hashing).*

**The asymmetry this creates:** a genuine user logging in only pays the cost factor once per login — e.g. 400–600ms, "almost imperceptible to the user." An attacker doing offline brute-forcing must pay that same cost *for every single guess*: "previously when they could try a billion attempts per second, now it comes down to just four or five attempts per second... instead of cracking users' passwords in a matter of days, now it will take them decades or even centuries."

![Cost-factor timing comparison](images/21_cost_factor_timing.jpg)
*[79:26] Whiteboard: a person icon → arrow → "400ms" per attempt, contrasted with the attacker's "1 billion" attempts collapsing to roughly "4-5/sec" once the slow hash's cost factor is applied to every guess.*

### Key takeaways
- Salting alone doesn't stop **offline brute-force** attacks: modern GPUs can compute billions of general-purpose hashes (SHA-256, MD5) per second, letting attackers try common passwords per-salt at massive scale.
- The fix is using **slow, purpose-built password-hashing algorithms** (bcrypt, scrypt, Argon2id) with a tunable **cost factor**, rather than fast general-purpose hashes.
- A tuned cost factor is imperceptible to a genuine login (hundreds of ms) but collapses an attacker's brute-force throughput from ~1 billion/sec to single digits/sec, turning a days-long crack into decades or centuries.

---

## 10. Sessions [79:38 – 84:24]

"We cannot possibly make our users enter their password every time they want to access our platform" — hence sessions. When a user successfully logs in, the server does three things:

1. **Generates a random session identifier**: a long random string, "ideally somewhere between 128 to 256 characters," generated by a cryptographically secure pseudo-random number generator. The reason for the length: "even if it is just 128 characters or 128 bits, we are making sure that there are more possible session IDs than the number of atoms in our universe," making guessing "almost practically impossible." (If an attacker *could* guess a session ID, they could hijack that session.)
2. **Stores the session identifier in a persistent store** — Redis ("provides a very fast setting and accessing time") or the primary database (Postgres/MySQL) — along with metadata: which user the session belongs to, when it was created (to support timing out / revoking / a default expiry, e.g. "7 days or whatever"), the IP address (so a user's dashboard can show sign-in locations), and the **User-Agent** request header (so the platform can tell the user "you're trying to access from a Chrome browser... from an Android phone... from an iPhone," etc.).
3. **Sends the session identifier to the browser and asks it to store it in a cookie.** Every subsequent request automatically carries this cookie; the server extracts the ID, looks it up in the store, and identifies the associated user.

![Session lifecycle: generate, store, cookie](images/22_session_lifecycle.jpg)
*[83:01] Whiteboard: step ① a random session ID example ("125a2@$...") annotated "128–256 [chars]"; step ② an arrow into "Database — Redis / Postgres" — the ID-generation and persistent-storage steps of the session lifecycle (step ③, sending the ID to the browser as a cookie, follows immediately after and is pictured with the HttpOnly/Secure/SameSite flags in the next section).*

He notes that even with JWTs (the stateless alternative, covered next), "the philosophy of identifying an authenticated user works pretty much the same way as a stateful workflow."

### Key takeaways
- A session ID must be long (128–256 chars/bits) and generated by a cryptographically secure PRNG — otherwise it's guessable, which would let an attacker hijack any session.
- The server stores the session ID plus metadata (user, created time, expiry, IP, User-Agent) in Redis or the primary DB, and sends only the ID itself to the browser via a cookie.
- Every request round-trips the cookie back to the server, which looks the ID up in the store to identify the current user.

---

## 11. Cookie Security Flags [84:24 – 89:55]

Three cookie configuration flags matter for a session (or JWT) cookie in production:

**1. `HttpOnly`.** If set to true, client-side JavaScript cannot read the cookie's value at all. This matters specifically against **XSS**: "if your site has an XSS vulnerability... if an attacker is able to run JavaScript in your user's browser through your platform... some potential JavaScript can read your local storage" — so storing a session identifier or JWT in `localStorage` is "always discouraged." `HttpOnly` on a cookie blocks exactly this: "JavaScript can also read cookies only if HttpOnly is not set to true."

**2. `Secure`.** If set to true, the browser only ever sends the cookie back over an HTTPS connection, never plain HTTP. This matters because "HTTP traffic can be intercepted on public networks, on public Wi-Fi or cafes by malicious ISPs" or a compromised router, or observed with a tool like **Wireshark** — an unencrypted cookie in transit can simply be read off the wire. `Secure` ensures the cookie is only ever transmitted over an already-encrypted connection.

![Cookie flags: HttpOnly and Secure](images/23_cookie_httponly_secure.jpg)
*[87:00] Whiteboard: ① "HttpOnly" with an arrow toward a crossed-out "XSS" (JS blocked from reading the cookie), ② "Secure" with "HTTPS / HTTP" (cookie only sent over encrypted connections).*

**3. `SameSite`.** Controls whether the cookie is sent on **cross-origin** requests, with three possible values:
- **`Strict`** — the cookie "will only get sent to the domain... where the request is originating from," i.e. your own site; a link to your site hosted elsewhere will not carry the cookie.
- **`Lax`** — the cookie is sent for top-level navigations (a direct link) but "will not get triggered for other types of elements like images or iframes."
- **`None`** — the most permissive; sent on all requests, but requires the `Secure` flag also be set.

His recommendation for a session-ID cookie: "you either want strict... or you never want to make it as none." This flag is previewed here specifically because it "prevents this whole class of attack which is called CSRF" (cross-site request forgery), covered in depth later.

![Cookie flags: SameSite and the CSRF preview](images/24_cookie_samesite_csrf.jpg)
*[89:20] Whiteboard: ③ "SameSite" with its three values "Strict / Lax / None" diagrammed against a browser/site icon, with "CSRF" written at the bottom as the attack class this flag helps prevent.*

### Key takeaways
- `HttpOnly` blocks JavaScript from reading a cookie's value — the key defense that makes cookie storage safer than `localStorage` for a session ID or JWT if the site ever has an XSS bug.
- `Secure` ensures the cookie is only transmitted over HTTPS, protecting it from network-level interception on untrusted networks.
- `SameSite` (`Strict` / `Lax` / `None`) controls whether the cookie rides along on cross-origin requests; `Strict` (or at minimum non-`None`) is recommended for a session cookie, and this flag is a primary defense against CSRF.

---

## 12. JWT & Stateless Authentication [89:55 – 106:25]

### 12.1 Structure

A **JWT** (JSON Web Token) is the stateless alternative to server-side sessions: instead of the server storing session data and handing the client only an opaque ID, "the whole session data... is sent to the user... sent to the front end, sent to the browser" directly, encoded into the token itself. The presenter demonstrates on **jwt.io** ("the official JWT site... called JWT.io"), which decodes a JWT into its three parts, shown in three colors:
- **Header** (green) — describes the token, including "what kind of algorithm was used."
- **Payload** (white/middle) — contains **claims**: "pieces of information that we manually store inside the JWT." Standard claims shown include `sub` ("the subject of the JWT... the actual user," e.g. a UUID or platform user ID) and `iat` ("issued at" — the creation timestamp, used to compute expiry). Custom claims can be added too — his example includes the user's `name` and an `admin` boolean flag.
- **Signature** (purple) — computed by signing the header and payload together with a secret (a randomly generated, cryptographically secure string) stored in a server environment variable.

![JWT structure on jwt.io](images/25_jwt_structure.jpg)
*[91:20] jwt.io's debugger: "Valid JWT / Signature Verified" with the decoded header (`alg`, `typ`), decoded payload (`sub`, `name`, `admin`, `iat` claims), and the signature-verification panel showing a valid secret.*

**Workflow:** after a successful password check (using the same hash+salt verification as before — "that does not change"), the server builds the JWT payload, signs it with the secret, and sends the resulting JWT to the client. The client stores it ("ideally in memory or in local storage in some cases or in cookies") and attaches it to every subsequent request, typically in an **Authorization header**. The server extracts the JWT, calls a `verify` function with the secret, and if the signature checks out, trusts the claims inside without needing to touch a database — "everything happens on the fly during runtime by checking just the JWT claims." This is JWT's main advantage: no database/cache round-trip per request, so "scaling is a lot easier."

### 12.2 Downsides

**1. Revocation is hard.** With sessions, logging a user out everywhere is just "delete that particular session from the database" — instant. With JWTs, "you cannot just delete a token from the client" once it's been issued and stored client-side; if an account is compromised and the user asks to be logged out of all devices, a pure stateless JWT system has no mechanism to comply immediately. Two community workarounds:
   - **Blacklisted tokens** — record a specific token (or user) in a deny-list in the DB/cache; the server rejects any request bearing that token even if the signature is otherwise valid.
   - **Short-lived access tokens + refresh tokens** — issue two tokens at login: an **access token** with a short expiry (5–10 minutes) and a **refresh token** with a longer expiry (1–7 days). The client uses the access token per request; once it expires (server returns `401 Unauthorized`), the client presents the refresh token to obtain a new access+refresh pair. If an attacker steals only the access token, its blast radius is capped at minutes; even a stolen refresh token expires within days.

![Refresh-token flow](images/26_refresh_token_flow.jpg)
*[100:29] Whiteboard: "② Short expiration" heading over `[access-5m, refresh-1d]`, with an arrow showing the token being renewed on a cycle — the access/refresh token rotation workaround for JWT revocation.*

**2. The payload is not encrypted — only base64-encoded.** He demonstrates: decoding the payload's base64 string reveals the readable JSON (id, name, admin flag, issued-at). Editing that JSON directly (removing the `e` from a name, "John Doe" → "John Do"), re-encoding it to base64, and pasting the modified string back into the JWT causes **signature verification to fail** — the server immediately detects tampering and rejects the request. The lesson: "this string is just a base64 encoded string" — never store sensitive information in a JWT payload, only information that's safe to expose to the client itself, since anyone can decode (though not undetectably modify) it.

![JWT tampering demo — invalid signature](images/27_jwt_tamper_demo.jpg)
*[103:15] jwt.io after the payload's `name` field was edited and re-encoded: the debugger flags "Invalid Signature" in red, and the bottom panel reports "signature verification failed."*

**3. Storage location is still an open problem.** `localStorage` is "still the most used solution" despite being "vulnerable to a lot of different kinds of attacks" since any JavaScript (including an XSS payload) can read it. The alternative, cookies, requires the same `HttpOnly` protection discussed earlier — "you are anyway back to our cookie-based solution."

### 12.3 His overall recommendation

"Unless you have specific scaling requirements like horizontal scaling... always prefer stateful authentication, always prefer sessions" — even with horizontal scaling needs, a distributed store like Redis can serve sessions across multiple servers, so JWT's scaling benefit rarely justifies its revocation/storage tradeoffs. If JWTs are used anyway: use **short expiration times** (minutes to hours, not days), implement the **refresh-token flow with server-side storage**, and always use **HttpOnly cookies rather than local storage**.

### Key takeaways
- A JWT encodes header (algorithm), payload (claims like `sub`/`iat`/custom fields), and a signature (HMAC/sign of header+payload with a server-side secret) — verifiable without a database lookup.
- JWT's core weakness is **revocation**: unlike sessions, there's no server-side record to delete. Workarounds are token blacklists and short-lived access tokens paired with longer-lived refresh tokens.
- JWT payloads are base64-encoded, **not encrypted** — readable by anyone, and any tampering breaks signature verification. Never put sensitive data in a JWT payload.
- Storage location remains contested: `localStorage` is XSS-exposed; cookies need `HttpOnly` (and ideally `Secure`/`SameSite`) to be safe.
- Default recommendation: prefer stateful sessions unless there's a specific horizontal-scaling need (which Redis-backed sessions can usually satisfy anyway); if using JWTs, keep expirations short and pair with a refresh-token flow.

---

## 13. Rate Limiting [106:25 – 111:58]

"Without rate limiting... an attacker, a malicious user, they can try thousands of requests per second, per minute, millions [or] billions of requests" of different username/password combinations against an authentication endpoint. Two bad outcomes follow: they may successfully brute-force into an account, or the sheer request volume may overwhelm ("crash") the server. Rate limiting should be **more restrictive on authentication endpoints** than on general service endpoints, and — because a single flat rule is easy to route around — should be implemented in **layers**:

1. **Per-IP rate limiting** — limit login attempts per IP in a time window (his example: "10 attempts per minute"). Stops simple automated attacks, but has real limitations: many users behind the same NAT/proxy (e.g. a university or office) share an outgoing IP, causing false positives, and attackers can trivially rotate IPs via **botnets, proxy networks, or VPNs**.
2. **Per-account limiting (account lockout)** — limit failed attempts per account, e.g. "five failures per 15 minutes should log the account [out] for 24 hours unless they contact support." This stops attacks that rotate IPs against one target account, but not an attacker trying **one password across many different accounts** (since no single account crosses its own failure threshold), especially combined with IP rotation.
3. **Global rate limiting** — a system-wide cap on login attempts (or failed attempts) per time window, e.g. "100 attempts per minute" system-wide. Once the attacker's aggregate volume crosses this threshold — even spread across many accounts and IPs — the system can "raise an alert," flag the incident, actively block offending IPs, and/or show a **CAPTCHA** to separate genuine users from automated traffic.

![Layered rate limiting](images/28_rate_limit_layers.jpg)
*[111:20] Whiteboard: the layered defense — "Per account" limiting (with the repeated password "12345" and an "IP" bracket denoting the rotation problem) feeding into "Global rate limit[:] 100" circled, the last-resort system-wide cap.*

### Key takeaways
- Rate limiting prevents both credential brute-forcing and volumetric server overload; it should be stricter on auth endpoints than general endpoints.
- A single-layer rate limit is bypassable: use **per-IP** (defeated by botnets/proxies/shared NAT), **per-account** (defeated by one-password-many-accounts "password spraying"), and **global** (the final backstop, triggering alerts/blocking/CAPTCHA) limits together.

---

## 14. Authorization Vulnerabilities: BOLA and BFLA [111:58 – 132:42]

### 14.1 Authentication vs. authorization, and where the confusion lives

Quick framing: authentication identifies *which user* is making a request; authorization determines "what are the permissions of the user, what are the activities that the user is allowed to perform." The bug class covered here comes from a very specific implementation confusion, illustrated with a concrete architecture: a **routing layer** (first entry point) → **handlers** (body parsing/validation) → **service layer** → **repository layer**.

![Authorization framing: "Who are you?" / "What can you do?"](images/29_authz_who_what.jpg)
*[112:17] Whiteboard: "Authorization issues" heading over two boxes — green "Who are you?" (authentication) and blue "What can you do?" (authorization) — framing the distinction the rest of the section builds on.*

Typical (flawed) setup: an authentication middleware ("require auth") runs at the routing layer, checking session cookie/JWT validity, plus some coarse authorization checks there too (e.g. "is the user a member/admin," or entity-level permissions like "read books"). The trap: "once the user is authenticated... we have this false sense of security that... the user is allowed to access any parts of any of the systems." Concretely: a request `GET /books?id=5` passes authentication and passes an entity-level "has read:books permission" check at the routing layer — but book #5 might not belong to (or be accessible by) the requesting user at all, and if the repository-layer query is just `SELECT * FROM books WHERE id = 5` with **no ownership check**, the wrong user's data is returned anyway.

**The fix pattern:** the query must include the authenticated user's ID from context, not just the requested resource ID — e.g. `SELECT * FROM books WHERE id = 5 AND user_id = context.userID`.

![Fix: add the ownership check at the query level](images/30_authz_missing_userid_fix.jpg)
*[118:37] Whiteboard: the corrected query circled — `select * from books where id = '5' and user_id = context.user` — the missing authorization check restored at the repository layer.*

### 14.2 Broken Object Level Authorization (BOLA / IDOR)

This class of bug — checking authentication/coarse authorization at the routing layer but never re-checking *object ownership* at the point of actual data access — is named **Broken Object Level Authorization (BOLA)**. It sounds "a little harmless," but "someone with more technical knowledge" can iterate every possible ID (books, invoices, payment records, ...) and "download every single invoice from our system," or tamper with account numbers, etc.

![BOLA: authorization checked at routing, not repeated at the repository](images/31_bola_admin_obscurity.jpg)
*[121:36] Whiteboard: "Broken Object Level Authorization (BOLA)" heading, over the routing→handler→service→repository box-and-arrow diagram from §14.1, annotated "Auth[entication]" / "Auth[orized]:invoice" — illustrating the layer (routing) where the check happens versus the layer (repository) where invoice `'5'` is actually fetched, with no re-check in between.*

### 14.3 Information leakage via 403 vs. 404

A subtler mistake: an endpoint that *does* check ownership, but leaks information through its **error responses**. If the server first fetches the invoice, then checks `context.user == invoice.userID`, and returns `403 Forbidden` on mismatch, this is "technically right... we are supposed to throw 403 errors... whenever we have an issue related to authorization" — but it also **confirms the resource exists**, even though the requester can't access it. An attacker probing IDs (e.g. `5, 17, 18, ...`) can enumerate which IDs are real just from the 403-vs-something-else pattern, "so that they can go ahead and plan another layer of attack" (e.g. social engineering against a confirmed-real invoice).

![403 Forbidden as an information leak](images/32_403_info_leak.jpg)
*[122:56] Whiteboard: the flawed pattern — `db.query(invoice-5) → check context.user == invoice.userID → 403 Forbidden` — technically correct authorization, but the 403 response confirms the record's existence to a probing attacker.*

**The fix:** fold the ownership check directly into the fetch query — `SELECT * FROM invoices WHERE id = 7 AND user_id = context.userID`. If the row belongs to someone else (or doesn't exist at all), the query simply returns **zero rows**, and the server responds with a uniform `404 Not Found` either way. "The attacker cannot tell the difference between an invoice that does not exist... versus an invoice that exists... but belongs to someone else" — denying them the existence-confirmation signal. This same pattern (auth check folded into the query, not a separate fetch-then-check step) applies to every mutating query too — update, delete, insert — not just reads.

![404 fix: fold the check into the query](images/33_404_fix.jpg)
*[125:56] Whiteboard: the corrected query with the `user_id = context.user` condition built in — "no row" → uniform "404 Not Found," giving the attacker no signal distinguishing "doesn't exist" from "exists but isn't yours."*

### 14.4 Broken Function Level Authorization (BFLA)

A related but distinct bug: **BFLA** is about restricting access to **sensitive functions** (especially admin-only ones) rather than restricting access to **data rows**. Example: an `/admin/invoices` endpoint intentionally has **no** per-user `WHERE` filter (an admin needs to see *every* invoice) — so the vulnerability isn't a missing object-ownership check, it's a missing **role** check: nothing stops a plain "member" user from calling this endpoint and seeing everything, if the only gate is "are you logged in," not "are you an admin." Fix: an explicit **role middleware** in addition to the permission middleware, checking the caller's role is `admin` before allowing the function to execute.

He illustrates the underlying anti-pattern here as **"security through obscurity"**: the only "protection" on this admin panel was not sharing its URL — "only the admin knows this URL" — rather than an enforced role check. "This is a very famous phrase in the world of web security... instead of providing actual security... you just hide information... and you just feel this false sense of security." Any authenticated user who discovers or guesses the URL (e.g. by monitoring network traffic) can call the API directly if there's no explicit role check behind it — "these kinds of vulnerabilities still happen in legacy systems where people try to provide security through obscurity" — merely being logged in is not the same as being authorized as an admin.

![BFLA: role check missing on an admin-only function](images/34_bfla_diagram.jpg)
*[127:56] Whiteboard: "Admins → /admin/invoices" with the endpoint's query `SELECT * FROM invoices` (deliberately no per-user filter, since admins see everything) — the gap being a missing role check, categorized alongside BOLA as "functions — BFLA / data — BOLA."*

### 14.5 IDOR / sequential IDs

Using **sequential, predictable primary keys** (`101, 102, 103, ...`) in URLs (`/invoices/102`) lets an attacker "guess... the existence of all the other" records just by incrementing — an enumeration-friendly pattern generally discussed under **Indirect Object References** / broken access control. Mitigation: use **UUIDs** as primary keys instead of sequential integers — random, URL-friendly, and non-enumerable (with a noted tradeoff of some database performance considerations to research separately).

![Sequential, guessable IDs](images/35_idor_uuid.jpg)
*[131:55] Whiteboard: "Broken access Control patterns" heading, with a run of sequential IDs (`100, 101, 102, 103`) underlined and a specific guessable example — `invoices/1002` — circled to illustrate how an attacker enumerates neighboring IDs (the UUID alternative discussed in the transcript at this point is a short-lived popup not captured as a separate frame).*

### Key takeaways
- Checking authentication/authorization only at the routing layer creates a false sense of security; **every** data-access point (down to the repository/query layer) must independently verify the requester owns or is permitted to access the specific record.
- **BOLA** (Broken Object Level Authorization, a.k.a. IDOR) = missing per-object ownership checks at the point of data access — fold the ownership condition directly into the query (`WHERE id = ? AND user_id = ?`).
- Returning `403 Forbidden` for "exists but not yours" leaks the record's existence to a prober; folding the ownership check into the query so a mismatch returns **zero rows** → uniform `404 Not Found` denies that signal. Apply this to every mutating query, not just reads.
- **BFLA** (Broken Function Level Authorization) = missing **role**-based gating on admin-only functions/endpoints — a distinct problem from missing object ownership, since these endpoints deliberately have no per-user data filter.
- "Security through obscurity" (hiding an admin URL instead of enforcing a role check) is not real security.
- Sequential, predictable IDs enable enumeration attacks; prefer UUIDs as primary keys.

---

## 15. Horizontal vs. Vertical Authorization Attacks & Mitigation Framework [132:42 – 138:34]

To avoid memorizing every named vulnerability individually, he offers a simplifying mental model with two categories:
- **Horizontal attacks**: "user A getting access to the resources of user B" — the scope widens *across* users at the same privilege level. **BOLA/IDOR** falls here.
- **Vertical attacks**: a user "widen[s] their scope vertically... getting access to more of our system's resources" — i.e. escalating privilege level (regular user → admin functionality). **BFLA** falls here.

![Horizontal vs. vertical authorization attacks](images/36_horizontal_vertical.jpg)
*[134:35] Whiteboard: two columns, "Horizontal" (user A → user B, labeled BOLA/IDOR) and "Vertical" (labeled BFLA, with an icon showing escalation to a higher-privilege function).*

**A four-part mitigation framework**, given as the practical takeaway for all authorization bugs:
1. **Centralize authorization logic** — don't scatter ad hoc checks throughout the codebase, where they're "prone to getting forgotten" or applied inconsistently; keep it in one place, easy for the whole team to understand, maintain, and scale.
2. **Default deny** — if authorization logic doesn't *explicitly* allow a permission/role/condition, deny by default. This means newly added resources or endpoints "are protected by default" even if a developer forgets to explicitly grant access to them.
3. **Test authorization specifically** — don't just test the happy path (a genuine user completing a flow). Explicitly test that user A cannot access user B's resources, that a "member" role cannot reach "admin" functions, and that an unauthenticated user cannot reach any authenticated resource — and automate these tests (in CI/CD) rather than relying on manual checks, since manual testing "cannot be as comprehensive" and will eventually miss a regression.
4. **Audit logs** — log every access to a sensitive resource (who, when, which endpoint) and specifically flag/log authorization **failures** (a user attempting to access another user's resource) as security events, so probing/attack attempts are visible for investigation.

![Authorization mitigation checklist](images/37_authz_mitigation_checklist.jpg)
*[137:45] Whiteboard: step "③ Test authorization specifically" illustrated with "user A / user B," "member → admin," and "unauthenticated → ?" cases — the mitigation checklist's testing step, alongside the other numbered steps (centralize, default-deny, audit logs).*

### Key takeaways
- Simplify the whole space of authorization bugs into two categories: **horizontal** (cross-user, e.g. BOLA/IDOR) and **vertical** (cross-privilege-level, e.g. BFLA) attacks.
- Mitigate systemically with four practices: centralize authorization logic, default-deny unless explicitly allowed, specifically (and automatedly) test authorization edge cases — not just the happy path, and maintain audit logs that flag authorization failures as security events.

---

## 16. Cross-Site Scripting (XSS) [138:34 – 151:12]

**Definition:** XSS is "when a malicious user or an attacker... manage[s] to get their JavaScript... to execute in a [genuine] user's browser... in the context of your platform." Why it's dangerous: JavaScript running in that context can read everything on the page including sensitive data, make API requests **impersonating the logged-in user** (since it has access to cookies/local storage, if not `HttpOnly`), redirect the user to phishing pages, or alter the page's content to trick the user.

![What attacker-controlled JS can do](images/38_xss_capabilities.jpg)
*[140:14] Whiteboard: "JS" circled, branching to "Sensitive [data]," an "API" call annotated "logged in [as the] user," an `HttpOnly` note crossed through, and "Phishing" — the capabilities of a successful XSS payload.*

### 16.1 Stored XSS

Worked example: a blogging/comment platform supports **Markdown** input. The client converts user-typed Markdown to HTML (he mentions **Remark** and **Rehype** as popular plugin-based libraries in the React ecosystem for this) and injects the resulting HTML directly into the DOM to render it — a legitimate need, since rendering user-authored formatting requires *some* HTML injection. If a malicious user finds "a hole somewhere" in the Markdown→HTML conversion and manages to smuggle a `<script>` tag through, and the server stores the raw converted HTML without sanitizing it, that script executes as genuine JavaScript for **every user who later views that comment** — a **stored** XSS, since the payload lives in the database and fires for every subsequent viewer.

![Stored XSS: comment → DB → every viewer](images/39_stored_xss_diagram.jpg)
*[141:44] Whiteboard: a comment box → arrow into DOM-render boxes → a database icon, with a `#Two...` heading example representing Markdown converted to rendered HTML — the stored-XSS pathway from submission to persistent, repeated execution.*

He references **React's** explicit warning naming convention: to render raw HTML in React you must pass it through an attribute literally called **`dangerously​SetInnerHTML`** — "the React team has intentionally set the name in a way that you are always warned... you are on your own and you have to be careful about XSS attacks." He demonstrates by searching Google for `dangerouslySetInnerHTML` and opening the **React documentation** page for it live.

![HTML injection point: where the `<script>` tag lands](images/40_html_script_injection.jpg)
*[143:34] Whiteboard: the rendered HTML structure being built — `<div>`, `<ul>`, `<li>` — with the injection point for a smuggled `<script>` tag inside the DOM-insertion flow.*

![React docs: dangerouslySetInnerHTML](images/41_react_dangerously_set_innerhtml.jpg)
*[144:24] The live React documentation page for `dangerouslySetInnerHTML`, including its cautionary text and a runnable Markdown-rendering code example — shown as the concrete illustration of "you are on your own" HTML injection in React.*

**The fix:** the server must **sanitize** user-submitted markup before storing it — detecting and stripping dangerous constructs like `<script>` tags — rather than persisting the raw converted HTML as-is.

### 16.2 Reflected and DOM-based XSS

Briefly noted as siblings of stored XSS: **reflected XSS** involves "rendering the script tag in your URL" (the payload lives in a request, e.g. a query parameter, and is reflected back into the response rather than stored), and **DOM-based XSS** is "pretty much the same as the scenario... setting the inner HTML property" but where the vulnerable sink runs entirely client-side. All variants share the same root cause.

![Reflected and DOM-based XSS via URL](images/42_reflected_dom_xss.jpg)
*[146:44] Whiteboard: "stored" and reflected XSS diagrammed together — "CD [DOM] — reflected [via] URL" and "DOM by XSS" — noting that the payload can arrive via a URL/query parameter rather than only via stored content.*

### 16.3 Root cause and defenses

"All of these vulnerabilities... [have] a single reason: user-defined content being treated as code rather than data" — the same code/data confusion as SQL and command injection, just occurring in the browser (HTML/JS context) instead of the server (SQL/shell context). Primary defense: **sanitize** every piece of user-provided content in the validation layer before storing or rendering it — "it does not matter whether it is a user-provided search query... user-provided HTML, or an image."

![Root cause: code vs. data, plus sanitization and CSP](images/43_xss_rootcause_csp_intro.jpg)
*[148:23] Whiteboard: an "(X)" (XSS) crossed out, branching to "Lang[uage]," "data" vs. "code," two circled "Sanitize" nodes, and "u[ser] query" / "htm[l]" / "img" — the unifying root-cause statement plus the sanitization defense, leading into CSP.*

**Secondary defense — Content Security Policy (CSP).** CSP is an HTTP response header telling the browser exactly "what kind of resources it is supposed to execute and what kind of resources it is supposed to block" — e.g. only run scripts from specific allow-listed domains, or **disallow inline scripts entirely** (which would have blocked the stored-XSS example above outright, since the injected script was inline). CSP can also restrict which domains images may load from.

![CSP mechanism](images/44_csp_mechanism.jpg)
*[149:13] Whiteboard: "CSP = Content Security Policy" heading, with an HTTP response header controlling which resources the browser is allowed to "execute" versus "block."*

He's explicit that **CSP is not itself a prevention** — it's a last line of defense: "the core reason for which your site is vulnerable to XSS, that you have to fix yourself first by properly sanitizing your user-provided inputs... CSP is configured just in case you forgot... in that case CSP can [be] your last line of defense, but it is definitely not a prevention."

![CSP is a last line of defense, not prevention](images/45_csp_last_line_defense.jpg)
*[151:03] Whiteboard: "CSP" (crossed through under "Prevention") reframed as "Fight XSS" — CSP positioned explicitly as a fallback/mitigation layer, not the actual fix.*

### Key takeaways
- XSS = getting attacker JavaScript to execute inside a victim's browser in your site's origin — enabling data theft, impersonated API calls, phishing redirects, and page defacement.
- **Stored XSS**: an unsanitized user-submitted payload (e.g. Markdown converted to HTML containing a smuggled `<script>` tag) is persisted and re-executes for every subsequent viewer. React's `dangerouslySetInnerHTML` is deliberately named to flag this risk.
- **Reflected XSS** (payload reflected from a request, e.g. a URL parameter) and **DOM-based XSS** (a client-side sink like innerHTML) are variants of the same root cause.
- Root cause (same as injection generally): user-defined content treated as code instead of data. Primary fix: sanitize all user-provided content before storing/rendering.
- **CSP** (Content Security Policy, an HTTP header) restricts what scripts/resources a browser will execute — a valuable secondary/last-line defense, but explicitly *not* a substitute for sanitization.

---

## 17. CSRF (Cross-Site Request Forgery) [151:12 – 155:01]

Covered deliberately briefly: "in my opinion CSRF is not a major threat to modern web applications... we still have legacy systems... but as long as you are working with latest technologies... most likely you are not going to face CSRF attacks."

**Mechanism:** browsers automatically attach a site's cookies to requests made to that site, **even if the request originates from a different site**. Worked example: you're logged into `bank.com` (browser holds its cookie); you then visit a malicious `evil.com` (via phishing link or otherwise), which contains an auto-submitting form or an image tag that triggers a request to `bank.com`. Because it's still *your browser* making that request, it attaches the `bank.com` cookie automatically — "the server of bank.com... will see the request as a genuine request and... let it get through," letting `evil.com` perform actions on your behalf at `bank.com`.

![CSRF mechanism: bank.com / evil.com](images/46_csrf_bank_evil_flow.jpg)
*[153:43] Whiteboard: "Bank[.com]" with a cookie icon, "evil.com" triggering a request that carries the bank cookie along, plus an image-tag trigger — the CSRF attack flow, labeled "CSRF."*

**Why he considers it low-risk today:** the `SameSite` cookie attribute (covered earlier) already defends against it by default — modern browsers default `SameSite` to `Lax`, and "unless your SameSite config is none, you're by default protected against CSRF attacks." A second line of defense is **CORS** configuration: "CORS is definitely not a security mechanism," but a backend's CORS config checking that a request originates from its own front end will cause the browser to block the response if it doesn't match — an incidental additional layer.

![CSRF defenses: SameSite and CORS](images/47_csrf_defenses.jpg)
*[154:23] Whiteboard: "CSRF" with "SameSite: Strict / Lax" and "CORS" listed as its two practical defenses in a modern stack.*

### Key takeaways
- CSRF exploits the browser's automatic attachment of a site's cookies to requests, even when those requests are triggered from a different, malicious site.
- The presenter considers CSRF a low priority for modern stacks specifically because the `SameSite` cookie attribute (default `Lax` in modern browsers) already blocks it by default, with CORS config as an incidental secondary layer.

---

## 18. Security Misconfiguration [155:01 – 161:10]

Three concrete misconfiguration categories:

**1. Secrets management.** "The most abused concept in backend secrets management." Never commit secrets (API keys, database passwords, encryption keys, JWT/auth signing secrets) into source code / version control — once committed, "everyone who has access to your GitHub repository... can now see all your secrets," and merely deleting the secret later isn't enough, since "that is still in your commit history." If a secret is ever accidentally committed, it must be **rotated (or deleted and recreated)**, not just removed going forward. Secrets belong in environment variables or an external secret manager — he names **AWS Parameter Store** and **HashiCorp Vault** as examples.

![Secrets management mindmap](images/48_secrets_management.jpg)
*[156:23] Whiteboard: "① Misconfig[uration] — Secrets," branching to "API key," "DB pwd," "encryption," "auth secrets," with an arrow into "Git" — the class of secret that must never reach version control.*

![.env / external secret stores vs. VCS](images/49_env_vs_vcs.jpg)
*[157:12] Whiteboard: a "source" node branching to "Git," ".env," and named external secret managers ("AWS [Parameter Store]," "Vault [HashiCorp]") — the safe places to keep secrets, contrasted with committing them to source control.*

**2. Debug mode / log level in production.** Local development typically runs at **debug** log level — printing detailed error messages with stack traces (which reveal function names, file structure, etc.) and verbose database information (explicit SQL queries, connection/transaction details). In production, log level should be set to **info**, suppressing all of that detail. If production is accidentally left at debug level, and production logs are ever breached, "the attacker can get a lot of information about how our code is structured... sensitive data about the user... about [the] database, etc."

![Debug-level logging leaking into production](images/50_debug_mode_production.jpg)
*[158:42] Whiteboard: "② [Misconfig]" with a `-log→Debug` branch to "err[or]:stacktrace" and "database" details, feeding into a circled "info" — the debug-vs-info log-level distinction and what leaks if debug output reaches production.*

**3. Security headers.** Beyond CSP (already covered), other HTTP response headers help prevent classes of attack — e.g. **`X-Frame-Options`**, which, if properly configured, prevents other sites from embedding your site inside an `<iframe>`. Without it, an attacker can frame your site and use **clickjacking** (or other concealed JS) to capture user interactions/credentials while the user believes they're interacting with the legitimate page. He notes that essentially every modern web framework (Node/Express, Go/Echo or Gin, Python/Django, etc.) ships **security-middleware packages that configure all of these industry-standard headers with a one-line change**, so there's rarely a reason to hand-configure them individually.

![Security headers: CSP and X-Frame-Options](images/51_security_headers.jpg)
*[160:42] Whiteboard: "Security headers" branching to "CSP" and "X-frame-options" (circled), with an "IP"/document icon illustrating the clickjacking/iframe-embedding risk these headers prevent.*

### Key takeaways
- Never commit secrets to version control — a deleted secret still lives in commit history, so a leaked secret must be **rotated**, not just removed going forward; use environment variables or a dedicated secret manager (AWS Parameter Store, HashiCorp Vault, etc.).
- Keep production log level at **info**, not **debug** — debug-level output (stack traces, raw SQL, connection details) becomes a data-rich target if production logs are ever breached.
- Configure security headers (CSP, `X-Frame-Options`, and others) — nearly every modern framework provides a one-line middleware to set all of them at once, defending against classes of attack like clickjacking.

---

## 19. Closing: The Boundaries Mindset & Further Resources [161:10 – 170:03]

**The unifying framework**, offered as the video's single most important takeaway: every vulnerability discussed — SQL injection (user input crossing into the database-query language), command injection (crossing into the shell), XSS (crossing from user markdown into HTML/JS), broken authorization (a request crossing the boundary of what a *different* user or privilege level should access) — "are all about the same fundamental thing, which is **boundaries**." Data crossing a boundary between systems, privilege levels, programming languages, or markup structures is where vulnerabilities are born. His concrete practice: every time you write code that touches a boundary, ask three questions — **"Where is data crossing a boundary? What assumptions am I making about the data? And what if those assumptions are wrong?"** He claims following this discipline "can avoid 99% of the vulnerabilities that modern backend applications suffer from."

**Defense in depth — no single layer is perfect**, so think in layers:
1. **Input validation** — the first line of defense, applied right after routing, so that by the time data reaches a handler "there should be no surprises."
2. **Parameterized operations** — always use APIs with explicit parameters (DB drivers, OS-level file/process functions) instead of string concatenation.
3. **Authorization checks at the point of access** — verify access where the access actually happens (e.g. the repository layer), not several layers upstream.
4. **Security headers and policies** (CSP, CORS, etc.) — not robust primary defenses, but they limit blast radius if something upstream fails.
5. **Monitoring and logging** — watch for and log suspicious activity, raising alerts.

The idea: even if one layer has a weakness, "an attacker has to bypass all these layers at once before they can cause any harm," which has "very less amount of chances." His closing framing: "security is not about learning a couple of techniques... it's more about being paranoid about your systems and the mindset that you bring before writing every single line of code."

**Recommended further resources:**
- **PortSwigger Web Security Academy** — made by the creators of **Burp Suite** ("a very famous ethical hacking / penetration-testing tool"); "a very comprehensive catalog about a lot of vulnerabilities... with practical labs and the theory... the computer science behind it," covering SQL injection, XSS, CSRF, clickjacking, SSRF, OS command injection, and OAuth/JWT-related vulnerabilities among others. He notes it's "completely free" and personally credits it for much of his own web-security learning.

  ![PortSwigger Web Security Academy homepage](images/52_portswigger_academy.jpg)
  *[166:35] The live PortSwigger site: "All learning materials" listing Web Security Learning Paths, "GraphQL API vulnerabilities," and a "Find vulnerabilities using Burp Suite" panel.*

- **OWASP** (Open [Worldwide] Application Security Project) and its **OWASP Top 10** — "a very famous list of current top vulnerabilities that modern systems suffer from," republished every few years; current entries mentioned include **Broken Access Control** (covering BOLA/BFLA), **Security Misconfiguration**, and **Injection**.

  ![OWASP Top 10 page](images/53_owasp_top10.jpg)
  *[167:35] The live OWASP Top 10 (2021) documentation page, listing the ranked list starting with "A01 Broken Access Control," "A02 Cryptographic Failures," "A03 Injection," etc.*

- **OWASP Cheat Sheet Series** (`cheatsheetseries.owasp.org`) — per-topic pages of good/bad practices and threats; he specifically calls out its **Authentication** and **Session Management** cheat sheets as covering good practices, why session IDs must be cryptographically secure pseudo-random values, and related best practices. He describes having "personally gone through all of these multiple times over the years," crediting it with building a broader "security mindset" across domains.

  ![OWASP Cheat Sheet Series homepage](images/54_owasp_cheatsheet_home.jpg)
  *[168:15] The live OWASP Cheat Sheet Series homepage, with its playing-card-suits logo and site branding.*

  ![OWASP Cheat Sheet Series — an individual cheat sheet, with the full topic index](images/55_owasp_cheatsheet_detail.jpg)
  *[169:25] The "SQL Injection Prevention Cheat Sheet" page open within the series, with the left-hand sidebar listing the full index of available cheat sheets (including Session Management, Authentication, Password Storage, and dozens of other topics).*

Final line: "This video by no means is comprehensive. Security... is a very huge concept, very huge domain. The goal of this video was just to make you aware of some of the things that you should think about while building your backend."

### Key takeaways
- Every vulnerability in the video reduces to the same idea: **data crossing a trust boundary** (between languages, systems, or privilege levels) without being properly treated as untrusted. Ask, at every boundary: where is data crossing, what am I assuming about it, and what if that assumption is wrong?
- Defense should be layered — input validation, parameterized operations, point-of-access authorization checks, security headers/policies, and monitoring/logging — so no single failure is catastrophic on its own.
- Recommended resources to go deeper: **PortSwigger Web Security Academy** (free, hands-on labs, made by Burp Suite's creators), the **OWASP Top 10** (ranked list of current top vulnerability classes), and the **OWASP Cheat Sheet Series** (per-topic best-practices reference, e.g. Authentication and Session Management).
- The video's explicit self-framing: this is an awareness-level tour, not a comprehensive security course — the linked resources are where to go deeper.

---

## Method

Notes compiled from the video's auto-generated captions (transcript), YouTube storyboard sprite sheets (for timeline mapping), and native-resolution (1920×1080) frames extracted directly from the downloaded 1080p60 video stream via PyAV at hand-picked timestamps, refined by comparing several nearby candidate frames per target. No frames required de-occlusion compositing (the presenter's webcam does not overlap the whiteboard ink in this video).
