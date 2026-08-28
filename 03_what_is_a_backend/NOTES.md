# 3. What is a Backend, how do they work and why do we need them?

- **Channel:** Sriniously ([video link](https://www.youtube.com/watch?v=6Ss4dJD9Kzg))
- **Duration:** 19:01 (1141s)
- **Uploaded:** 2024-09-24
- **Views (at time of fetch):** 188,457
- **Series context:** Video 3 of the "Backend from first principles" playlist. Closing lines flag it as the last high-level overview video before the series moves into hands-on backend-engineering principles.
- **Description (author-provided):** "In this video I want to show a very high level overview of whats, hows and whys of backend systems." Includes a Discord community invite link and the tags `#backend #nodejs #golang #softwareengineering`.
- **Presenter / demo identity:** The AWS console used in the demo is signed in under the account name "K Srinivas Rao" (visible URL-encoded as `K%20Srinivas%20Rao` in the AWS top bar). The demo domain is **sriniously.xyz**, registered with Namecheap, with two demo subdomains: `backend-demo.sriniously.xyz` and `frontend-demo.sriniously.xyz`.
- **Chapters (author-defined):**
  - 0:00 – What is a backend?
  - 0:56 – How backends work?
  - 7:30 – Why do we need backends?
  - 10:20 – How frontends work?
  - 12:40 – Why can't we write backend logic in frontends?
- **Note on section boundaries below:** the numbered sections in these notes follow the author's chapter topics but are boundary-adjusted by a few tens of seconds against actual content shifts in the transcript — e.g. the "browser is our runtime" explanation (~12:53–13:27) is content-wise a continuation of the frontend walkthrough, so it is kept in Section 4 and Section 5 is started at 13:29 (just after it) rather than exactly at the 12:40 chapter mark.
- **A note on the demo tooling:** throughout the video the presenter draws directly on top of both a blank canvas and live screen-recording frames using **Excalidraw** (visible in the browser tab/toolbar) — hand-drawn diagrams and screen captures are frequently combined in the same shot.
- **ASR quirk key** (see `transcript.md` for the full list): "Senus doxyz" = **sriniously.xyz**; "enginex"/"engx" = **nginx**; "sbot" = **Certbot**; "pn2" = **PM2**; "course"/"cor headers" = **CORS**; "E2 instance"/"a instance"/"in a s" = **EC2 instance**/**in AWS**. Quotes below use these corrected forms rather than the raw ASR text (which is preserved as-is in `transcript.md`).

---

## 1. What is a backend? [0:00 – 0:56]

The video opens with the "traditional" textbook definition before promising a more concrete, hands-on view.

- A backend, "in its traditional definition[,] is a computer which is listening for HTTP or websocket or grpc or any other kind of request through an open port... whether it is 0 or 443 which is accessible over the Internet so that clients or other front ends can connect to it[,] send data to it or receive data depending on the kind of request."
  - (Note: "0" is almost certainly an ASR mis-hearing of "80"; the port-80/443 pairing is used consistently later in the video's DNS/firewall demo.)
- It is called a **server** "because it provides or it serves some kind of content" — either static files (images, JavaScript files, HTML files) or JSON — "and it also accepts data if this client sends something."
- The presenter explicitly frames this as "a fair definition of what a back end is and how it works," but says he wants to give "a holistic view to actually see the components physically[,] how they work behind the scenes," which sets up the demo-driven walkthrough that follows.

**On screen [0:50]:** an Excalidraw sketch of the concept — a server/computer icon (drawn as a monitor on a stand) labeled "= 80 / 443" (its listening ports), joined by a wavy line to a large blob shape representing the wider network/internet; a second wavy line connects a cluster of small square "client" icons on the lower left. A rough double-line diagonal shape sits between the icons, sketching the request path between clients and the server.

![Backend definition diagram](images/01-backend-definition.jpg)
*[0:50] Hand-drawn Excalidraw diagram: a server icon labeled with ports 80 and 443, connected by a wavy line to a large blob (the network/internet), with a separate wavy line linking small square "client" icons to the same server.*

---

## 2. How backends work? [0:56 – 7:30]

The presenter walks through a live, deployed example end-to-end: "I have a backend server which is deployed in AWS so let's take that as an example." He opens a demo page, hits an endpoint, and gets back "some sample data the back end is serving." He then reloads with the browser's Network tab open and cache disabled "so that we get the appropriate status code," and traces that single request all the way from the browser to the server, hop by hop. (He notes in passing that "we will cover request and response in a later video" — the actual anatomy of an HTTP request/response is out of scope here; this video stays at the level of the physical path a request takes.)

### 2.1 Domain name → DNS server [~1:38 – 2:41]

- The first thing visible in the request is the **domain name** — the demo domain plus a subdomain (ASR: "Senus doxyz"; confirmed on-screen spelling: **sriniously.xyz**).
- This points to checking the **DNS server**. The presenter simplifies DNS heavily for this overview: "DNS has different types of Records[;] you can use A records to point to a particular IP and you can use CNAME Records to point to a particular domain name or subdomain."
- On his own DNS panel (Namecheap "Advanced DNS" for sriniously.xyz), he highlights that among his other domains/subdomains there are "two A records," one of which is `backend-demo`, "pointing to a particular IP address."

![DNS records panel](images/02-dns-records.jpg)
*[2:42] Namecheap "Advanced DNS" panel for sriniously.xyz: A Record `@` → 76.76.21.21; A Record `backend-demo` → 54.175.148.96; A Record `frontend-demo` → 54.175.148.96; CNAME Record `www` → cname.vercel-dns.com; TXT Record `@` (google-site-verification).*

### 2.2 IP address → the EC2 instance [~2:41 – 3:14]

- That IP address "is of an EC2 instance which is in AWS." He switches to the AWS console → EC2 → Instances, and shows "the public IP address that we just saw in our DNS config" matches the instance's public IP — confirming that the `backend-demo` subdomain resolves to this exact machine.

![EC2 instance summary](images/03-ec2-instance.jpg)
*[3:10] AWS EC2 "Instance summary" for `i-0ceeff0026e2dac12 (bffp-3)`: Public IPv4 address 54.175.148.96 (matching the DNS A record), Instance state "Running," Private IPv4 172.31.87.253, Public IPv4 DNS `ec2-54-175-148-96.compute-1.amazonaws.com`, Instance type `t2.micro`, region us-east-1 (N. Virginia).*

### 2.3 The AWS firewall / security group [~3:14 – 4:21]

- Before the request reaches "the particular computer," it passes "through a firewall which is the AWS native firewall. The firewall has to allow some kind of request to go through." This is configured via the instance's **security group**, which "basically means that using this we can specify what are the ports we want to allow... to be accessible over the internet."
- Three ports are allowed: one port "to log into our AWS instance to terminals or command [prompt]" (i.e., **SSH, port 22**) plus the **HTTPS** and **HTTP** ports.
- He stresses this is an important gate: "if we don't allow these two ports[,] like 443 for allowing https traffic or 80 [for HTTP] traffic, if you don't allow it[,] the AWS will block it right here and our request won't be able to reach our server."

![Security group inbound rules](images/04-security-group.jpg)
*[4:08] EC2 Security Group `sg-01e673bbd53c1f385` ("bffp-3", description "For demoing backend and frontend"). Inbound rules (3 permission entries): SSH/TCP/port 22, HTTPS/TCP/port 443, HTTP/TCP/port 80 — all with Source `0.0.0.0/0`. Banner confirms "Inbound security group rules successfully modified."*

### 2.4 The reverse proxy (nginx) and SSL (Certbot) [~4:21 – 5:51]

- Once inside the instance, the request hits a **reverse proxy** — "a server which sits in front of other servers so that we can manage different types of redirects or configs from a centralized space instead of changing the configs in every single server." For this, the demo uses **nginx** (ASR: "enginex").
- In the nginx config, the presenter points out **Certbot** (ASR: "sbot") is used "to assign SSL certificates automatically," and that the config "is listening for Port 80 in our AWS instance and it is redirecting that request to Port 443" (an HTTPS request) — that redirect logic is managed by Certbot automatically.
- The part he manually configured is the `server_name` field — set to the subdomain `backend-demo` — and the proxy rule: any request that reaches this domain (already routed here by DNS) gets redirected by the nginx config to **localhost:3001**, "which is the port our server is running on[;] our node server is running on[,] and this is the final redirection."

![nginx reverse-proxy config](images/05-nginx-config.jpg)
*[5:33] Terminal: `batcat backend.conf` (a syntax-highlighted `cat`) showing `/etc/nginx/conf.d/backend.conf`. Key lines: `server_name backend-demo.sriniously.xyz;`, `proxy_pass http://127.0.0.1:3001;` plus `proxy_set_header` directives (Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto); an SSL block (`listen 443 ssl`, `listen [::]:443 ssl`) with certificate paths under `/etc/letsencrypt/live/backend-demo.sriniously.xyz/`, each line tagged `# managed by Certbot`; a second `server` block that returns a 301 redirect from `backend-demo.sriniously.xyz` on port 80 to HTTPS, and returns 404 for any other host on port 80 — all "managed by Certbot."*

### 2.5 PM2 process manager and the final hop [~5:51 – 6:33]

- To check what's actually running on the box, he runs **`pm2 list`** (ASR: "pn2 List") — "we are using pn2 to manage our processes." The output shows "two process[es] running[:] one for front end and another for back end[,] and this is a node server[;] this is the final hop."
- He confirms the loop by also calling the `/users` endpoint directly on localhost from the instance and getting "the same response" as over the public domain: "from the point of view of this instance[,] our server[,] our node server is running in Local Host and we [are] using engine[x] and domain names to route requests to our local server over the Internet." (The transcript's ASR renders the port called here as "2001"; given the server was established on port 3001 throughout this section, this is almost certainly a mis-transcription of 3001 rather than a different port.)

![pm2 process list](images/06-pm2-list.jpg)
*[6:10] Terminal: `pm2 list` inside `/etc/nginx/conf.d`. Two processes, both version 0.39.2, mode `fork`, user `ubuntu`, watching `disabled`: id 2 "backend" — pid 4301, uptime 14h, 0% cpu, 26.4mb mem, status online; id 0 "frontend" — pid 3853, uptime 14h, 0% cpu, 25.9mb mem, status online.*

### 2.6 Summarizing the full hop-by-hop path [~6:33 – 7:30]

- The presenter recaps the entire chain: "our request starts here in the browser[,] it goes to our DNS server[,] then that goes to our AWS servers[,] and it goes through a firewall[,] and that reaches our AWS instance[,] right[,] and that request is then reaches ng[in]x[,] and that finally forwards that request to our Local Host 3001[,] our final server[,] so it goes through all these hops until it finally reaches our server."
- He also notes the local-development equivalent: "when we're developing in our Local Host you can just open your browser and go to Local Host 3000 / users and you'll see the same response" as in the AWS instance. (He says "3000" here; given the backend was set up on 3001 throughout this section, this is most likely a verbal slip for 3001 — port 3000 is the frontend's port, introduced in the next chapter.)
- He then re-opens the DevTools response for the `/users` request and draws over it, tracing the same hops visually.

![Request flow, re-traced on the live DevTools panel](images/07-request-flow-summary.jpg)
*[7:13] The presenter re-opens the DevTools "Headers" pane for the `/users` request (Request URL `https://backend-demo.sriniously.xyz/users`, Status 200 OK, Remote Address 54.175.148.96:443, Server `nginx/1.24.0 (Ubuntu)`, X-Powered-By `Express`) and draws colored ovals/arrows over it, re-labeling the same hops just walked through: DNS, AWS, Firewall, and Nginx. (The JSON visible on the left, behind the panel, is the dummy `/users` payload — an array of fake user records with fields like id, name, username, email, address, phone, and company.)*

---

## 3. Why do we need backends? [7:30 – 10:20]

Having shown *how* a request travels, the video pivots to *why* this machinery exists at all, via a concrete social-media example.

- **The Instagram-like example:** "imagine you're scrolling through your Instagram feed and you come across your friend's posts[;] as usually you like them[,] you click on the like button[,] and on the other side your friend gets a notification that you like[d] their post. So between you clicking on the like button and your friend getting the notification[,] what exactly happened? Now that is where the concept of backend comes into play."
- Step by step: "you click on the like button[,] the app send[s] a request to the server[,] the server passes that request and sees who is the user[,] and it finds your name or your ID or whatever[,] and then it persists and save[s] that[,] the data[,] the action of you liking it — it has[,] the server has to save it in some kind of way[,] usually in a database[;] it saves that information[,] and then it checks who is the user[,] the user who[se] post you like[d][,] and it finds that user's ID[,] and it sends a notification — it triggers some kind of action that sends a notification to that user[,] and the user gets a notification in their phone." (The ASR renders this as "passes"; the intended sense — the server receiving and handling the request — is unaffected either way.)
- **Why must this be centralized?** "All these interaction[s] that happened between you clicking on the like button and your friend receiving the notification — there has to be some kind of server[,] a centralized computer[,] that has to have all kinds of information about all the users[,] because... your app is designed[,] it is customized according to your needs and your profile and all the people you follow[,] and all the actions that you can perform on your account[;] similarly[,] that is the case for your friend — they only receive the notification that is intended for them[,] but a server has to have all kinds of information[,] right[,] all kinds of information[,] of all kinds of state[,] so it has to be centralized."

![Like/notification flow diagram](images/08-like-notification-flow.jpg)
*[9:09] "Why?" diagram: two green phone-shaped rectangles (each showing a simple checkmark/list icon on its "screen," representing two different users' devices) are connected through a small central shape by a large looping arrow — illustrating the like-and-notification round trip between one user's phone, the centralized server, and a friend's phone.*

- **Condensing the backend's job to one word:** "if you try to condense down... the responsibility and the use of backend to a single word[,] it will be this[,] data[,]... the need to fetch data[,] the need to receive data[,] and the need to persist data somewhere[,] and any kind of actions and every kind of action that deals with data."
- **The obvious follow-up question, posed by the presenter himself:** "why not just do everything on the front end[,] right[,] since that is also some kind of device or some kind of computer depending on what you are using[?] So why not do it here[,] why not connect to the database here[,] and why not do every kind of actions that servers do[,] and since everything is distributed everywhere[,] we'll have better performance[,] right[,] technically[?]" He calls this "an excellent question," and says answering it requires first understanding how frontends actually work — the pivot into the next chapter.

![Backend condensed to "data"](images/09-backend-equals-data.jpg)
*[9:57] Diagram: the word "Backend" (circled, orange) with an arrow pointing down to `"data"` (underlined, with a flourish) — the single-word answer to "what does a backend do?" To the left, in blue, the next question is already being written: "Why frontend?" — the transition into asking why this logic can't just live client-side.*

---

## 4. How frontends work? [10:20 – 13:29]

To answer "why not just do it all in the front end," the presenter runs the same kind of live, end-to-end demo, this time for a **Next.js application deployed on the same AWS EC2 instance**, on the `frontend-demo` subdomain.

- **The first document:** "what we see here is the first document that the browser fetches... it calls this domain name[,] and if you look at the response[,] it is an HTML file. The browser fetches the HTML file and all the resources — for example[,] all these JavaScript and all the images[,] the fonts[,] and the CSS files — all of those different things are fetched in different[,] different requests, after we have our primary HTML file."
- **Routing is identical to the backend demo:** the `frontend-demo` A record "points to this particular IP address, and if you trace that[,] we land here[,] which is the EC2 instance[,] and we can see that this is the same public IP address"; ports 443 and 80 must again be allowed through the firewall for HTTPS/HTTP traffic to get through; and the nginx config is "most of the things are the same[,] same as it was in our backend server... but the thing that is different is here we are listening for this domain which is the front end demo[,] and whatever traffic that comes to here we are redirected to the Local Host 3000 instead of redirecting to 3001." The Next.js frontend server then "serves the files — which is the JS file[,] the CSS file[,] and the HTML file — which are sent over the network to our browser."
- **Painting and hydration:** "after we receive our main HTML file[,] what the browser does is it goes through all these resources — the JavaScript files[,] the CSS files[,] and the fonts — and it fetches them one by one. Once it fetches all the CSS... it paints our window[;] that's how we get all these styles[,] the background black[,] and these fonts and these button styles. And once the browser fetches all the JavaScript files[,] that's when it hydrates all the event listeners for buttons and any kind of interactions... for example[,] if you click on this button[,] this is what it happens[:] it redirects to another page — that happened because the browser fetched all the JavaScript[,] added all the event listeners[,] and that's how the button started working."

![Frontend network waterfall](images/10-frontend-network-waterfall.jpg)
*[10:34] Chrome DevTools Network tab loading `frontend-demo.sriniously.xyz` (a default "Create Next App" starter page — "Get started by editing `app/page.tsx`," with "Deploy now" / "Read our docs" buttons). 16 requests, 267 kB transferred, 501 kB resources, Finish 1.17s, DOMContentLoaded 474ms, Load 932ms. Separate requests are visible for: the HTML document (3.4 kB), two `.woff` font files (66.6 kB and 68.2 kB), `next.svg`, a CSS stylesheet (3.1 kB), several JS chunks (webpack, a 54.2 kB bundle, a 32.1 kB bundle, a `main-app` bundle, a small `page` bundle), the `vercel.svg` / `file.svg` / `window.svg` / `globe.svg` icons, and `favicon.ico` (26.2 kB).*

- **The key architectural difference:** "whatever front end logic that you have written[,] whatever the JavaScript that you have written[,] is all fetched by the browser from our server[,] and it is executed by the browser in our machine[,] in [the] client's machines[,] right? So the browser is our runtime[,] compared to our traditional backends... where we sent a request[,] the server processed the request and sent us the result — so the actual processing happened on the server. It is exactly the opposite for [the] front end[,] where it sends us the code[,] but the browser runs the code — whatever logic that is run[,] it is run by the browser. So that is a key difference to notice here."

![Browser-as-runtime diagram](images/11-browser-runtime.jpg)
*[13:18] Diagram: the same server icon used in the opening definition diagram is connected via arrows to a circular icon and down to a monitor/browser-shaped icon, while a separate looping arrow on the right traces repeated execution — illustrating that, unlike the backend (where the server does the processing), the frontend server merely delivers code that the browser itself then runs.*

---

## 5. Why can't we write backend logic in frontends? [13:29 – 19:01]

### 5.1 Browser sandboxing, in general [~13:29 – 15:32]

- "There are a couple of issues that we find here[,] right[,] because browser runtimes are often sandbox environments[,] which means they are isolated from our operating systems[,] the processes[,] and the file system — everything is an isolated environment[,] which means the code can only access [a] limited amount of resources[:] for example[,] the DOM[,] which is the document object[,] and browser APIs — for example[,] local storage or cookies — and external APIs[,] but only if the external API has the all the required amount of headers." (CORS is flagged here as a topic the series "will [cover] in a future video in much more depth.")
- **CORS, in brief:** "you can imagine [CORS] as a policy[,] a security policy of browsers[,] which restricts JavaScript code['s ability] to call external APIs which [are] not the same as the current domain." Example: the frontend app lives on `frontend-demo.sriniously.xyz`, so it "can only call resources or... fetch resources and call external APIs which are in the same domain[;] if we try to call a different domain[,] then the browser will block the request because of [CORS] policy," though "there are ways to get around that[,] which are through HTTP headers[,] which we will explore later."
- **Why this restriction exists:** "essentially[,] what a browser is doing is [that] it is fetching code from a remote server and executing it in the... user's browser[,] and if it's not careful enough or isolated enough[,] the remote code can easily access data or files from [the] user's computer[,] which is not a good thing." Example given: imagine going to a website with no idea what its own code actually does — the transcript is garbled here ("you have no idea what is the prent code of that website"), most plausibly meaning the site's front-end code — and "if browsers did not isolate environments[,] that code can easily get access to your file system[,] copy all your files[,] your sensitive details[,] and send it to their servers[,] right[?] So that is a very scary idea — that's why browsers have all these security policies."

### 5.2 Reason 1 — Security concerns [~15:32 – 16:02]

- "The security policies of browsers are so restrictive[,] and oftentimes a back[end] needs to access [the] underlying file system[,] whether it's to write to a log file or access environment variables[,] and browsers won't allow that — that is a huge restrict[ion] for a backend server."

### 5.3 Reason 2 — CORS / calling external APIs [~16:02 – 16:26]

- "You cannot call external APIs whenever you want[,] unless that API has all the appropriate CORS headers[,] and since we don't have control over all the external APIs[,] this is also a big deal-breaker[,] because backend servers often need to connect to other servers and fetch data from multiple places[,] so we cannot have this restriction."

### 5.4 Reason 3 — Databases [~16:26 – 17:47]

- "The server runtime has access to all [the] native database drivers[,] for example [`pg`] for [Postgres] and [the] MongoDB [driver,] and that allows it to communicate efficiently with databases. These drivers are written to work in environments that can handle socket connections[,] handle binary data[,] and maintain persistent connections — things that browsers cannot do."
- **Connection pooling:** "backend servers maintain a list of connection[s,] which is often called a connection pool[,] to our database server[,] so that it does not have to create and destroy connections again and again[,] because backend servers receive thousands and thousands of requests in seconds[,] and if they do the connecting and destroying logic with each request[,] the database server is going to get overwhelmed and it cannot handle that load." Browsers, by contrast, "are not designed to maintain persistent connections to databases[,] and even if they were[,] each user would need to open their own [database] connection... overwhelming the database server with too many connections[;] there is also no easy way to manage connection pooling or efficient query execution from the browser environment[s]."

### 5.5 Reason 4 — Computing power [~17:47 – 18:43]

- "Front-end applications, as we use them, are everywhere — it could be a smartphone[,] it could be a desktop[,] it could be a laptop[,] and any kind of environments that we can imagine[,] even a computer which has [256 MB] of RAM and... a single-core processor[,] and the user might not have enough computing power to perform some heavy business logic[,] and things will start to lag and sometimes break because of the load. So[,] for that reason[,] if it's a centralized backend server which serves and [caters] to a large number of clients[,] we can easily increase its memory and CPU whenever we want[,] and we can easily deal with the load."
- "We can continue this list as long as we want[,] but this should give you a fair idea that keeping backend logic in front end is not a good idea — that is assuming if we can do it in the first place."

![Final list of reasons](images/12-why-not-frontend-list.jpg)
*[18:16] Completed whiteboard: "Why can't we write backend logic in frontend?" with four numbered reasons: 1) Security concerns –, 2) CORS, 3) Databases, 4) Computing power.*

### 5.6 Wrap-up [~18:43 – 19:01]

- "Great — now we have seen what a backend is[,] why do we need it[,] and how does it work[,] on a very high level. Now[,] this is a very good place to be in before we start our journey of learning backend engineering. Now let's explore what are these principles and why we should learn [them] in this particular way" — closing out the video and setting up the next one in the series.

---

## Key takeaways

- A backend, at minimum, is "a computer which is listening for HTTP or websocket or grpc or any other kind of request through an open port... accessible over the Internet," serving static files, JSON, or accepting client-sent data.
- A single request travels a long chain of infrastructure before it "does" anything: **browser → DNS server (A/CNAME records) → cloud provider's network (AWS) → the instance's public IP → firewall/security group (ports 22/80/443) → the instance itself → reverse proxy (nginx, with Certbot-managed SSL) → the actual application process (managed by PM2) listening on a local port (3001 for the backend demo, 3000 for the frontend demo).**
- The whole point of a backend, condensed to one word, is **data** — fetching it, receiving it, persisting it, and acting on it — and it must be centralized because it alone holds the full, cross-user state (e.g., who liked what, who should be notified) that any single client only ever sees a personalized slice of.
- Frontends and backends have an inverted execution model: a backend server *processes* a request and returns a result; a frontend server merely *delivers code* (HTML/CSS/JS) that the **browser itself executes** — "the browser is our runtime."
- Browsers deliberately sandbox that runtime (isolated from the OS, processes, and file system; limited to the DOM, browser APIs like localStorage/cookies, and CORS-permitting external APIs) because they are executing code fetched from a remote, un-vetted server — without that isolation, remote code could read and exfiltrate a user's local files.
- Four concrete reasons backend logic can't simply move to the frontend: (1) **security** — backends need file-system/env-variable access browsers forbid; (2) **CORS** — backends must freely call arbitrary external APIs, which browsers block cross-origin without the right headers; (3) **databases** — native DB drivers need persistent socket connections and connection pooling that browser environments can't provide (and letting every browser tab hold its own DB connection would overwhelm the database); (4) **computing power** — client devices vary wildly (down to ~256 MB RAM, single-core), whereas a centralized server's CPU/memory can be scaled on demand.

---

*Method: transcript, chapters, and storyboard sprite sheets fetched via yt-dlp; visual segments mapped from the sprite sheets and cross-checked against the transcript; 12 frames extracted at native 1920×1080 from a locally downloaded 1080p60 stream using PyAV (yt-dlp format 299), with candidate-window scans used to land on the cleanest, most complete state of each diagram/screen; verified against the transcript and on-screen text in a dedicated review pass.*
