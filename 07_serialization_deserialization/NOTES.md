# 7. Serialization and Deserialization for backend engineers

- **Channel:** Sriniously
- **Video:** [7. Serialization and Deserialization for backend engineers](https://www.youtube.com/watch?v=vzg90tY3uM0)
- **Duration:** 21:48 (1308s)
- **Uploaded:** 2024-12-11
- **Views at capture time:** 65,707
- **Series:** "Backend from first principles" (video 7 of the playlist)
- **Description (verbatim):** "In this video we understand what is serialization and deserialization, where do we use it, why do we use it and the importance of it." The description also links a Discord community (`discord.gg/NXuybNcvVH`) and a personal site, "Nerd out about the history of technologies here" (`fascinatingtechhistory.xyz`), and tags `#backend #nodejs #golang #softwareengineering`.
- **No chapters** were set by the uploader; the section breakdown below is inferred from the whiteboard's own visual structure (an Excalidraw canvas) and the transcript's topic shifts.
- **Format:** hand-drawn whiteboard explanation (Excalidraw, dark canvas, white/red/pink strokes) for the first ~16 minutes, followed by a live demo (a "Vite + React" test frontend paired with Burp Suite's HTTP history) for the closing ~5–6 minutes.
- **Assumption noted:** the presenter's webcam is a small picture-in-picture square in the top-right corner throughout and never overlaps the drawn content, so no compositing/occlusion removal was needed for any image below.

---

## 1. Recap: client, server, and the HTTP request [0:00 – 2:29]

The video opens mid-sentence on "what is serialization and deserialization," then backs up to recap material from earlier videos in the series. The presenter draws a **client** (a stick figure with a monitor icon, labelled "Frontend") and a **server** (a tall rectangle), connected by request/response arrows.

- The client is described as "a browser... let's say it's Chrome," referred to in "typical technical language" as the **front end**.
- The server "usually" runs on **localhost**, or "somewhere remote in cloud" — the presenter names **AWS**, **GCP** ("gcp"), and **Azure** as example remote hosts.
- Client and server communicate via "some means of network communication": **HTTP** ("our traditional REST API endpoints"), **gRPC**, or **WebSocket**. The presenter notes "we have different means of communications for clients and servers to communicate with each other."
- For this example, and "throughout the series," the focus is **HTTP** / "our traditional REST API style communication."
- The client is assumed to be **a JavaScript app** — "can be a react or angular or view [Vue] any JavaScript framework or Library" — since "usually most of the client side apps are built with JavaScript" and are "highly interactive."
- To send a request, the client "has to make an HTTP request" (already covered "in the previous videos"). He sketches the shape of an HTTP request: a method ("get etc etc"), a **URL** (`http://domain.com/...`), then **headers**, then the **request body** below that. "This is how front end sends the data — the request with all the information that is required, or the client wants to send to the server." The server then "responds with some response which the client is able to parse and make sense of" (ASR: "pass" = *parse*, see transcript header).
- The chapter's actual focus is framed here: **"how clients and servers can make sense of the data that is being received or the data that is being sent."**

**Image 1** ([images/01_title.jpg](images/01_title.jpg), t≈0:02): The video's opening title card on the Excalidraw canvas — red handwritten text "Serialization and Deserialization" circled in red.

**Image 2** ([images/02_client_server_http_request.jpg](images/02_client_server_http_request.jpg), t≈2:28): The recap diagram — a stick-figure client labelled "Frontend" connected by arrows to a server rectangle, with the HTTP request shape sketched below: `GET` / `POST`, a URL (`http://domain.com/path`), and a dashed box representing the request body.

## 2. The core problem: different languages, different data types [2:29 – 4:12]

The presenter sets up the concrete problem: "the client is a Javascript app and the server can be a rust app — right, the web server is built with rust language."

- Example: in JavaScript, the client sends an object — `{"name": "John"}` (drawn as `"name": "John"`) — in the request body, and it "reaches the server which is a rust server."
- **The question:** "How does the server take this data and is able to make sense of it in its own format, in its own data types?" — because "JavaScript and rust have completely different data types."
  - JavaScript: "a completely Dynamic language... not compiled."
  - Rust: "very strict when it comes to types... a compiled language."
- Restated generally: **"How does one data type that is transmitted over a network... reach another machine... and is able to make sense of that data and perform some business logic and send some response"** — and then how does the original client "again make sense of that response and... show some UI or perform some business logic"?
- This question — "how does this all come together" — is the setup for introducing the OSI model and, ultimately, serialization standards.

**Image 3** ([images/03_js_object_vs_rust_struct.jpg](images/03_js_object_vs_rust_struct.jpg), t≈4:00): The whiteboard drawing of the concrete example — a JS object `"name": "John"` on the left, a circled oval labelled "RUST" on the right, and a tangle of curved arrows between them illustrating the unanswered question of how the data crosses from one language's representation to the other.

## 3. A quick primer on the OSI model [4:12 – 6:03]

Before discussing data transmission over the internet, the presenter gives a deliberately shallow pass over the **OSI model**:

- "If you're a CS student you might have already come across it; if you're not, then you don't have to completely master it or understand every aspect of it" — explicitly calling out **IP packets** and **data frames** as details that are not required.
- He recommends getting "a high level overview" from other resources: "there are a lot of good resources in YouTube or any other platform... going too deep into this is out of scope for this video and will probably take too much time, and people who are way better than me have explained this in a way better format."
- The two layers that matter for this discussion: the **top layer is called the application layer**, and after all the layers in between, "the bottom layer is called physical layer" ("or you can call it top, call it bottom, does not matter — these two are on the opposite end of each other"). The same stack exists on the server side too: application layer at top, physical layer at bottom, "and there are layers in between."

## 4. Two machines, one internet: framing the problem as a protocol design exercise [6:03 – 7:25]

The presenter reframes the OSI discussion as a thought experiment: **"imagine if you were asked to solve this problem — the problem that we have two machines that are in different locations and they are connected over the internet... let's say over the cloud — and you have to come up with some way, or some technique, or some protocol... so that clients, or one machine, is able to send data to another machine and they should be able to parse that data and make sense of it in a way that it is language agnostic."**

- He draws both machines' OSI stacks (each labelled "Application" at the top and "Physical" at the bottom) and connects them at the physical layer via a cloud shape with two monitor icons, representing the two machines linked "over the internet."
- **"A very obvious and common solution that you might come up with is figuring out a common standard"** — defined as "just a fancy way of saying you will come up with some set of rules, and you will ask both the clients and the server to agree that this is the standard, or this is the format" for sending/receiving data.

**Image 4** ([images/04_osi_layers_application_physical.jpg](images/04_osi_layers_application_physical.jpg), t≈6:40): Two parallel vertical stacks, each labelled "**Physical**" at the layer shown (the "Application" label for each stack, drawn higher up the canvas, is scrolled just above this crop — only its underline strokes are visible at the top edge) — representing the client's and server's OSI layers — joined at the bottom by a cloud shape (the internet) with a monitor icon on each side and bidirectional arrows, illustrating "two machines... connected over the internet."

## 5. The solution: a common standard [7:25 – 9:13]

Building on the "common standard" idea, the presenter walks through the full round trip:

- When sending data to the server, the client "transforms or converts whatever the logic is from that language" (e.g., JavaScript) "to this standard, this format," and sends it over the network.
- On receiving, the server "takes that data from that standard and converts it into its own standard" — e.g., "it converts it into a **struct in Rust**" — and "understands the data format and whatever it needs to do."
- When sending the response back, the server converts its data "from Rust struct into this standard, this common format," and sends it over the internet; "the client reads it and parses it into JavaScript" and can then "do whatever it needs to do."
- **"This is a solution. What is the solution? The solution is coming up with a serialization standard [—] common standard that the both client and the server agree to send and receive data."**
- **First restatement, with a forward-reference to a future topic:** *"[Serialization and de]serialization is basically converting to and from data to a common format so that during transmission or storage — we'll get to the storage part [later] — but from this example we can say that the serialization and deserialization is basically converting data from and to a common format."* (i.e., besides transmission — this video's focus — serialization/deserialization also applies to **storage**, which the presenter flags as a topic for later in the series without covering it here.)
- **Working definition given here:** *"Serialization and deserialization is basically converting data from and to a common format while [in] transmission, so that it is domain agnostic, or in this case language agnostic, that machines and servers and clients from different domains and different languages from different environments are able to make sense of that data and are able to respond to that data."*

**Image 5** ([images/05_common_standard_solution.jpg](images/05_common_standard_solution.jpg), t≈8:16): The completed solution diagram — the two "Physical"-labelled machine stacks joined by the internet cloud, with "**Common Standard**" written beneath it; two curved arrows sweep up from below into the "Common Standard" label, one from a "**JS**" annotation at bottom-left (partly cut off, presumably "JS Object") and one from "**RUST STRUCT**" at bottom-right — illustrating each side's native format being converted to/from the shared standard.

## 6. Backend is a huge domain: picking the popular technologies (protocols) [9:13 – 9:57]

Before diving into serialization standards specifically, the presenter makes a scoping note he says he's "already mentioned": **"backend is a huge domain and there are a lot of Technologies — hundreds of technologies — that is used in the industry, so it's impossible to understand the concepts behind all of those Technologies."** The approach for this video and "this whole playlist": **"we'll go with the most used Technologies."**

- Example for data transmission: "there are a lot of Technologies getting used" — he names **HTTP**, **WebSockets**, and **gRPC** — but "we'll go with HTTP since REST APIs are still the most common means of communication over the Internet between clients and servers."
- Career advice aside: **"as a backend engineer, if you are aware of and have good experience in HTTP then you're good to go — you can learn all these other Technologies along the way; you just need something which is used all of the industry to get started and get some experience, and you can learn Technologies as you progress over your career."** (ASR: "used all of the industry" — likely intended as "used across the industry.")

**Image 6** ([images/06_serialization_standard_note_protocols.jpg](images/06_serialization_standard_note_protocols.jpg), t≈9:50): A "**Serialization Standard**" oval connected to a "**Note**" oval, from which lines fan out to the protocol names **HTTP**, **WS** (WebSocket), and **GRPC** — the technologies just discussed.

## 7. Backend is a huge domain: picking the popular technologies (databases) [9:57 – 11:06]

The same scoping logic is applied to databases: **"in the same way, for databases we have a lot of different types of databases — we have relational, right, we have non-relational."**

- **Relational** examples named: **Postgres** ("postgress"), **MySQL**, **SQLite**.
- **Non-relational** examples named: **MongoDB**, **DynamoDB** ("from AWS").
- Choice for the playlist: **"in this playlist we'll go with Postgres — it's one of the most popular relational databases and is used by a lot of companies, and [is] mostly the first choice these days for a lot of startups and Enterprise servers."**

**Image 7** ([images/07_note_databases_list.jpg](images/07_note_databases_list.jpg), t≈10:50): The "Note" oval fully expanded — protocol branches **HTTP / WS / GRPC** at top, and below, two labelled groups: **"Relational"** (Postgres, MySQL, SQLite) and **"Non-Relational"** (MongoDB, DynamoDB).

## 8. Serialization standards: text-based vs. binary [11:06 – 13:07]

**"In the same way we have different types of serialization Standards, and we will go with a popular one — the one that gets used... I won't give a number, but if I had to given number, I'll say 80% of the time — which is JSON."** (ASR grammar as transcribed: "if I had to given number.") JSON is described as **"one of the most popular serialization and deserialization standards that gets used for client and server communication."**

- **"We have other standards for serialization [and] deserialization that does not necessarily get used for HTTP communication, but definitely gets used for serialization"** — named: **YAML** ("yl") and **XML**.
- **JSON, XML, and YAML together are called "text based serialization."**
- A second category exists: **"binary format."** "In binary format we have again different types, and the most popular one is called **Protobuf**" (Protocol Buffers); "we have other formats also... etc etc."
- Summary: **"for serialization standards we have text based and binary format, and inside text based we have different types called JSON, YAML, XML — and for now we will only focus on JSON since that's the most popular choice for text based communication between clients and servers."**

**Image 8** ([images/08_json_classification_text_binary.jpg](images/08_json_classification_text_binary.jpg), t≈13:00): The classification diagram — "**Serialization Standard**" pointing to a circled "**JSON**" labelled "Client" (with a small arrow toward an illegible word, presumably "Server") and, via a second arrow, toward a "**Text Based Serialization**" label; "**XML**" and "**YAML**" are listed to the left as the other text-based formats, and "**Binary Format**" is circled at the bottom as the second top-level category (the presenter names "Protobuf" as its most popular example in the same breath, though the word itself falls just outside this particular crop — visible in the following frame, Image 9).

## 9. What is JSON? [13:07 – 14:00]

**"Let's jump into JSON — this is what a typical JSON object looks like."**

- **JSON stands for JavaScript Object Notation.** "You can read more about JSON's history and its evolution from other resources," but "just to give an idea... from the looks of it, and from the behavior, [it] looks very similar to a JavaScript object — and that's why you can understand why it's name[d] like that." However, **"it is not limited to JavaScript, and it is used everywhere."**
- Named use cases: **configuration files**; **HTTP REST API transmission** between clients and servers; **log files** — **"JSON is a very popular choice for logging application data or server data during runtime."** "It has a lot of use cases; for this [video's] use case we are going to focus on transmission."
- The example JSON object shown reads:
  ```json
  {
    "name": "John Doe",
    "age": 30,
    "isDeveloper": true,
    "skills": ["JavaScript", "React", "Node.js"]
  }
  ```

**Image 9** ([images/09_json_typical_example.jpg](images/09_json_typical_example.jpg), t≈13:16): "**Protobuf**" handwritten at the top (the binary-format example named in section 8), directly above the pasted "typical JSON object" example (`name`, `age`, `isDeveloper`, `skills` array), which is circled in red and labelled "JSON."

## 10. JSON syntax rules and nested objects [14:00 – 16:08]

Looking at the example, the presenter walks through JSON's rules — **"completely human readable, and that is one of the strong points of JSON — it was made to be human readable"** — and its "pretty fundamental" data types:

- **Structure:** "things to focus here is we have a starting brace and then ending one and all the keys are inside double quotes" (ASR: "CIS" = *brace*; "codes" = *quotes*, per transcript header).
- **Keys:** "so this is one rule you have to follow: the keys will be inside double quotes and they will be strings. You cannot make any other data type as a key. Keys will be inside double quotes and there will be strings." (ASR: "Cotes"/"codes" = *quotes*, per transcript header.)
- **Values:** "in the value it can be a string, or it can be a number, [or] it can be a boolean, or it can be an array, or it can be another object" — **"JSON can be a nested object also."**
- **Nested-object example (added live to the "John Doe" object):** an `"address"` field is added, opening a new brace, containing `"country": "India"` and a `"phone number"` field given as a number, `123456` (spoken as "3 4 5 6" but written `123456`), then a closing brace for the nested object.
- **Recap of the rules, restated:** "there has to been starting braces and ending braces, and the keys will have to be inside double quotes and... will be strings, and in the value you can provide an string, a number, a boolean, or an array, or a nested object — which will again have the same characteristics of the initial object: there'll be keys which will be inside double quotes and there'll be strings, and they will have values again in the same characteristics." **"That's all you need to know about JSON — this is one of the most popular serialization standard that we use during client and server communication."**

**Image 10** ([images/10_json_structure_address_annotated.jpg](images/10_json_structure_address_annotated.jpg), t≈15:41): A zoomed-in, annotated view of the JSON example — opening/closing braces and several keys circled in red — with the nested object added underneath:
```
"address": {
  "country": "India",
  "phn": 123456
}
```

## 11. Demo: capturing the request/response JSON with Burp Suite [16:08 – 17:26]

**"Let's just see a simple demo — in fact, let's just see our earlier demo that we saw in the previous video, and this time we'll focus on the request and response format... the serialization and deserialization format, and see how it looks like."** The presenter switches to a live browser demo, re-using a small test frontend (a "Vite + React" app, seen in the browser tab title) built in an earlier video of the series, this time inspecting traffic with **Burp Suite** ("BP Su interface" in the ASR transcript) rather than just reading it in the frontend.

- **"Let's just hit the post API that was here — post books"** — he opens Burp Suite's **HTTP history**, expands the relevant entry, and goes to the request. **"This is a post request, and we are calling this path `/api/books`."**
- **Request body inspected:**
  ```json
  {
    "id": 3,
    "title": "Book 3",
    "author": "Author 3"
  }
  ```
  **"Here we can see our earlier discussed JSON format — we have a brace, and we have all the keys that are [in] double quotes, and those are strings, and we have a number here, and two strings, like ID, title, and author. This thing gets transmitted over the network."**
- The Vite+React demo app's sidebar (visible in the captured screenshot) lists the other demo routes built across the series: **Static** (Fetch Books, Post Book), **Dynamic route with path params** (Fetch User 123, Fetch User 456), **Query params** (Search for query), **Nested route** (Fetch Post 456 for User 123), **Route versioning and deprecation** (Fetch Products v1, Fetch Products v2), and **Catch-all route**.

**Image 11** ([images/11_demo_burpsuite_request_response.jpg](images/11_demo_burpsuite_request_response.jpg), t≈17:12): The Burp Suite "Proxy > HTTP history" view: left pane is the Vite+React test app's route-picker sidebar; right pane shows Burp Suite's Request panel (raw HTTP headers plus the JSON body `{"id":3,"title":"Book 3","author":"Author 3"}`, circled in pink) and Response panel (a JSON `"data"` array containing book objects 1–3).

## 12. Mental model: what happens below the application layer doesn't matter [17:26 – 19:00]

Returning to the OSI model, the presenter gives backend engineers a simplifying mental model: **"if you went deep into the OSI model, you must have come across that from [the] application layer... it gets converted into data frames, etc., etc., it gets converted into IP packets, and there is [a] transmission layer, and in the end it gets converted into bits — 0 1 0 1 stuff — network related stuff."**

- **"So as a backend engineer, the thing you have to focus [on] here is the mental model you should have: you can assume that you have this client and you have this server. The client has to adhere to a particular standard — let's say this is JSON — and the server has to understand this standard called JSON. We transmit this, the server understands this, and returns some data again in JSON format."**
- **"With respect to your knowledge of OSI model, which has different layers, [through] which the data gets converted into different formats — from data frames to IP packets to physical bits that get transmitted with voltage signals over optical fiber, etc. — the mental model to have is: in [the] application layer [it] gets converted into JSON. As a backend engineer... that's all your responsibility — it does not matter what format it gets converted into after this point; that is not of your concern."**
- **"So it gets converted into different formats, and then in the end 0 1 0 1, and then again it reaches the server[,] reaches 0 1 0 1 — that's it, [it] reads all the bits and does all the network related stuff, [and] then it again gets converted into JSON only, on the server side also — [it] does not matter what the intermediary steps convert the data into, that does not matter. Before... receiving[,] in the receiving end of the server, the data again gets converted into this JSON format only, and the server only gets to read the JSON — so you don't have to worry about all the intermediary steps."**
- While making this point, the presenter begins drawing colorful annotations directly over the Burp Suite request/response panes from the previous section: looping cyan/blue strokes over the top of the request headers and purple/blue strokes over the top of the response headers, an orange arrow and a large pink "X" mark bridging the two panels, and a big yellow oval encircling "JSON" written in magenta across the middle of both panels — visually tying the request's JSON body to the response's JSON body.

**Image 12** ([images/12_demo_json_content_type_annotation.jpg](images/12_demo_json_content_type_annotation.jpg), t≈18:20): An early stage of the colored annotation — cyan/blue loops over the top of the Request panel and purple/blue loops over the top of the Response panel, an orange arrow, a large pink "X" mark bridging the gap between the two panels, and a yellow oval encircling "JSON" written in magenta across the middle.

## 13. Walking through the request → server → response JSON flow [19:00 – 20:33]

Tying the mental model back to the concrete demo: **"this is the request JSON that the client sends, and the server understands this, and it takes this ID and all these information and adds it here, and responds with another JSON — right, it's another JSON."**

- **Response JSON structure:** "again we have the opening brace and ending brace; we have one key which is an array, and each array has an object" (i.e., each element of the array is itself an object) "— again it is also in JSON format. You can see all the keys are in double quotes, and it has values in number and string formats, and this is an array" — matching the `"data": [ {...}, {...}, {...} ]` array of book objects shown earlier.
- **"It's received by the client, and the client understands it — and if you see here, we are rendering it here, so the client is able to receive this data from the server and it is able to make sense of it; it is able to parse it, and it is able to render it in its own way"** (ASR: "pass" = *parse*, per transcript header). In this case the client is JavaScript, "but it can be PHP also, etc., etc." **"This is how JSON flow looks like in [a] client-server model."**
- The colorful annotation from the previous section keeps building as the presenter talks through the flow (see Image 13 below).

**Image 13** ([images/13_demo_json_flow_colorful_annotation.jpg](images/13_demo_json_flow_colorful_annotation.jpg), t≈19:28): The same annotation with more layered on top — a large green loop now spans across the top of both panels, additional pink/magenta circles ring individual response entries (`"id":1`, `"id":2`), and loose teal doodles are scattered over the unrelated sidebar buttons on the left — while the earlier cyan/purple loops, orange arrow, pink "X," and yellow-JSON oval from Image 12 remain visible underneath.

## 14. Closing summary [20:33 – 21:48]

The presenter closes by reiterating that this topic is conceptually light despite its importance: **"in real life scenarios, [serialization and] deserialization do not have a lot of concepts — it is a phenomena in the backend world that exists; you have to know that it exists."** He restates the round trip one more time: **"JSON getting transmitted by the client to the server, the server parsing it, understanding it, making sense of it, and responding with appropriate data to the client, and again the client parsing it, understanding it, making sense of it — this whole flow is called serialization and deserialization"** (ASR: "passing" = *parsing*, per transcript header).

Final summary statement: **"Serialization and deserialization are the techniques using which data is converted into a common format, a standard format, so that clients can send data to the server in that format, and the servers can receive that data, make sense of [it], parse it, and perform the business logic, and send the data again in that common format so that the client can again do the same thing."** Paraphrased close: serialization and deserialization are basically about dealing with a standard format so that data is understandable across domains and languages — **"that's all there is to it in serialization and deserialization."**

**Image 14** ([images/14_closing_title.jpg](images/14_closing_title.jpg), t≈21:45): The video's closing card, drawn directly over the demo screen — "**Serialization**" (pink/orange) and "**Deserialization**" (green) handwritten and circled in blue/purple, marking the end of the lesson.

---

## Key takeaways

- **Serialization/deserialization exists to solve one problem:** two machines (client and server) may be written in completely different languages with completely different, incompatible data types (e.g., a dynamic, uncompiled JavaScript client vs. a strictly-typed, compiled Rust server) — yet still need to exchange data meaningfully over a network.
- **The solution is a common, agreed-upon standard** ("common standard") that both sides convert to and from: the sender serializes its native data into the standard before sending; the receiver deserializes the standard back into its own native types (e.g., a Rust struct) — and vice versa for the response.
- **As a backend engineer, the OSI model detail below the application layer is not your concern.** The mental model: application-layer data gets converted to JSON, sent as data frames → IP packets → physical bits, and reconstituted as JSON again at the other end; everything in between "does not matter" to the backend engineer.
- **Backend has "hundreds of technologies"** — the practical strategy is to learn the most-used one first (HTTP for transmission, Postgres for relational databases) and pick up others later in your career as needed.
- **JSON (JavaScript Object Notation)** is the serialization standard used "80%" of the time (the presenter's own rough estimate) for client-server communication, and is one of three common **text-based** formats alongside **XML** and **YAML**; the alternative category is **binary format**, whose most popular example is **Protobuf**.
- **JSON is human-readable by design**, structurally simple (opening/closing braces; keys are always double-quoted strings; values may be strings, numbers, booleans, arrays, or nested objects with the same rules recursively), and used beyond HTTP transmission — also in configuration files and log files.
- **In practice**, both the outgoing request body and the incoming response body are JSON — captured live in the demo as a `POST /api/books` request body `{"id":3,"title":"Book 3","author":"Author 3"}` and a response body containing a `"data"` array of book objects — with `Content-Type: application/json` marking the format on the wire.
- Named technologies for context/scope, without deep-diving into any beyond JSON: **HTTP, WebSocket, gRPC** (data transmission); **Postgres, MySQL, SQLite** (relational databases); **MongoDB, DynamoDB** (non-relational databases); **XML, YAML** (other text-based serialization); **Protobuf** (binary serialization).

---

*Method note: notes compiled from the yt-dlp-fetched auto-caption transcript, the video's storyboard sprite sheets (for coarse content mapping), and 14 frames extracted at native 1920×1080 resolution from the locally downloaded video stream (yt-dlp format 299, 1080p60) using PyAV-based exact-timestamp extraction; each target window was refined by scanning ±20–40s at 1s/2s steps and selecting the most complete, unoccluded frame before the next erase/transition ("t-1 rule"). No presenter occlusion compositing was required — the webcam PiP never overlaps the drawn content.*
