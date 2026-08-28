# 15. Full text search using Elasticsearch for blazingly fast search

- **Channel:** Sriniously
- **Video:** [Full text search using Elasticsearch for blazingly fast search](https://www.youtube.com/watch?v=7_sovzAhRSM)
- **Duration:** 32:07 (1927s)
- **Uploaded:** 2025-07-05
- **Views at fetch time:** 20,658
- **Series:** "Backend from first principles" — video 15/25
- **Chapters:** none provided by the author (confirmed via yt-dlp — this video has no chapter markers). Section breaks below are derived from the talk's own topic shifts and the whiteboard/screen content.
- **Description (verbatim):** "In this video we discuss what is the problem with performing search based workflows in traditional relational databases. What is the advantage tools like Elasticsearch offer, how they work and when to use them." The description also links a Discord community (discord.gg/NXuybNcvVH), tags `#backend #nodejs #golang #softwareengineering`, and links the author's side project on tech history (fascinatingtechhistory.xyz).
- **Format:** talking-head presenter recorded over a dark hand-drawn whiteboard (Excalidraw-style infinite canvas) for the first ~19 minutes, then a screen recording of a live code/browser demo for the rest.

**ASR normalization note (applies to quotes below):** the auto-captions render Postgres as "posgress", `ILIKE` as "I like", Apache Lucene as "lucine"/"Lucion", "full text search" as "cool text search" in one spot, and Logstash as "Lock stacks". Quotes below use the corrected spelling only where it's an obvious proper-noun transcription artifact; wording/word-order is otherwise left verbatim.

---

## 1. The 2005 e-commerce catalog: when `LIKE` stops scaling [0:00 – 2:58]

The talk opens with a scenario: it's 2005, you're a software engineer at a growing e-commerce company (growth attributed to "the com bubble"), and your task is to build a search API over a catalog of **around 5,000 products**. The straightforward relational-database query for this is:

> "select star from products where name is like laptop"

On the whiteboard this is written more precisely as:
```
SELECT * FROM products
WHERE name ILIKE '%laptop%'
   OR description ILIKE '%laptop%';
```
The `%` wildcard symbols match "any characters that comes before and comes after" the search term, and the query checks both the `name` and `description` fields. At 5,000 products, this "life is very simple" — searches for "laptop" return in about **50 milliseconds**.

Then the company grows rapidly to **millions of products**. The same `ILIKE '%...%'` query that once returned in 50ms now takes **30 seconds**. Customers and the presenter's manager are both frustrated, and the ask isn't just "make it faster" — new requirements pile on:

- **Relevance ("smarter" search):** "when someone searches for laptop, you want to show the most relevant results faster... instead of showing a laptop bag, we want to show a MacBook Pro first."
- **Typo tolerance:** customers in a hurry during sale time frequently mistype. The auto-captions render this passage as "instead of writing laptop, they are writing laptop pretty frequently" — an ASR garble that flattens the intended typo into the same word twice. The whiteboard makes the actual example explicit, spelling out both "laptop" and the mistyped "labtop" (see image below), and the spoken goal is to still "return relevant results for laptop instead of laptop" (i.e., correct for the typo).
- Overall: faster, relevant, and robust to typos.

The presenter frames this explicitly as the origin story: "with all these requirements, this is the story of why search engines like Elasticsearch came into place."

![2005 story: SQL LIKE query and the 50ms-to-30-second scaling problem](images/01_intro_sql_scale.jpg)
*[~2:10] Whiteboard: "2005", the `SELECT * FROM products WHERE name ILIKE '%laptop%' OR description ILIKE '%laptop%';` query, and a hand-drawn "50 ms → 30 sec" annotation illustrating the query's slowdown as the catalog grew from 5,000 to millions of products.*

## 2. Why search engines like Elasticsearch exist [2:58 – 3:58]

Immediately after listing the new requirements, the board shows the typo example ("laptop" / "labtop") again, then the presenter draws the "Elastic search?" heading — the pivot point of the talk, introducing the tool that will address speed, relevance, and typo tolerance together. He states the goal is "to get the intuition of it," i.e., an intuitive rather than deeply mathematical explanation.

![Typo example (laptop/labtop) leading into the "Elastic search?" heading](images/02_typo_elasticsearch_transition.jpg)
*[~3:14] Whiteboard: "laptop" / "labtop" (the typo-tolerance example) with the "Elastic search" heading being introduced directly beneath it.*

## 3. The librarian analogy: two fatal flaws of `ILIKE` search [3:58 – 8:48]

The presenter introduces an extended analogy: **your Postgres database (or any relational database) is like a librarian** who knows exactly where every book is located — but has one fatal flaw.

**Flaw 1 — no index, only linear scan.** If you ask the librarian for the location of a random book, "the librarian has to look through every single book in every single shelf in the whole library one by one." Worked example: you ask for a book about "machine learning." The librarian checks book 1, *Harry Potter and the Philosopher's Stone* — no match, "moving on." Checks book 2, *Game of Thrones* — no match, "moving on." Checks book 3, *Introduction to Machine Learning* — "finally has a match and it returns that." The librarian must keep this up for the whole library; depending on library size this "might take a few minutes to a few hours, in fact a few days if it's a huge library" — the presenter gives the example of **a library with 10 million or 1 billion books**.

**Flaw 2 — no concept of relevance.** If the librarian finds two books — one titled *Introduction to Machine Learning* and another where the phrase "machine learning" is "just mentioned in the last page" on an otherwise unrelated topic — the librarian "returns both of these books in any order it wants." It might rank the barely-relevant book first and the well-titled book second, even though the reader clearly wants the title match first and probably doesn't want the barely-relevant one at all.

Mapping this back to databases: an `ILIKE '%...%'` query is "exactly how the librarian looks for books in a huge library" — "the database has to scan every single row, examine every single text field and perform pattern matching character by character." It's thorough but "painfully slow," and it has no sense of which result is most relevant — a highly relevant row "might be in the position of let's say [1],000 or 10,000."

**Historical context — the information explosion (~2005):** around the same time, "the information explosion happened" — many websites, servers, and databases were being built. Named examples: **Google** was "processing billions of web pages," indexing and crawling them; **Amazon**, as an e-commerce company, was "cataloging millions of products"; **LinkedIn** was "indexing millions of profiles." These companies "cannot afford to wait 30 seconds for search results" — the presenter notes that today "even 2 seconds of delay is considered a crazy amount of delay" for latency, and that search needs to operate in milliseconds, because these companies are "making millions and millions of dollars every single second" and latency directly hurts conversion and user base.

The solution didn't come from nowhere: "the answer came from decades of research... computer scientists have been studying how to get the results fast and keep them relevant... since the 1960s."

![Librarian analogy: bookshelf, librarian figure, and the two fatal flaws (speed and relevance)](images/03_librarian_relevance.jpg)
*[~5:47] Whiteboard: a bookshelf and stick-figure librarian being asked for "machine learning" books, with "Relevance" written below — representing the two fatal flaws (linear scan speed, and no relevance ranking) discussed in this section.*

## 4. The inverted index, Apache Lucene, and the BM25 relevance algorithm [8:48 – 19:08]

**The key idea — flip the problem.** Instead of searching through every document to find matching terms, "what if we flipped the problem... what if we inverse the problem?" This is the birth of the **inverted index**: rather than scanning content to find terms, you pre-build an index of terms that points to content. "Instead of going through the content and finding the terms, we have the terms and through the terms we find the content. We just inverted the search. That's why it's called inverted index."

**Worked example (as drawn on the board):**
- Card "machine": *"Introduction to Machine Learning"* (page 1, 15, 23); *"The Machine Age"* (page 5, 89); *"Coffee Machine Manual"* (page 1)
- Card "learning": *"Introduction to Machine Learning"* (page 1, 16, 24); *"Learning to Cook"* (page 3, 12); *"Deep Learning Fundamentals"* (page 2, 45, 67)

The presenter notes this is simplified for illustration — in practice, a book like *Introduction to Machine Learning* would use the words "machine" and "learning" "most likely... hundreds of times throughout the book," not just 3 pages.

With this index built at storage time (when books "arrive" on the shelf), the librarian no longer scans the whole library — it looks the term up directly, which is both faster and enables relevance ranking, because the index also records *how often* and *where* a term appears.

**Apache Lucene and Elasticsearch's history.** The inverted index "is the thing that powers Elasticsearch." Elasticsearch itself "is not a completely new invention" — it's built on **Apache Lucene**, described as "the key inverted-index-based technology" underlying Elasticsearch and many other tools. The presenter is explicit that Elasticsearch is not the only option: "these days even relational databases like Postgres also have support for full text search," and most full-text-search tools are built on Apache Lucene under the hood.

**Relevance scoring.** The presenter frames understanding the internals as optional: "if you just want to make use of the tool and build a service, then you can easily refer to docs, take the example and just use it... you don't have to completely understand all the technologies... unless you are writing another library about Elasticsearch or creating an alternative to Elasticsearch, all that knowledge is not going to help you a lot." With that caveat, he explains that a term present in a book's **title** gets "a significant boost to its relevant score," and a term appearing more frequently throughout the book is "another significant relevance booster." In the worked example, *Introduction to Machine Learning* ranks first because the term is both in the title and used most frequently; *The Machine Age* ranks second (title match, less frequent use); a third book ranks third (title match, even less frequent).

**The BM25 algorithm.** Elasticsearch's relevance scoring is driven by an algorithm called **BM25**. In Elasticsearch, "a single entity is called a document" — "it's a JSON document, kind of like MongoDB." BM25 sorts results using several parameters, drawn on the board as a numbered list:

1. **Term frequency** — how often a particular term (e.g., "machine") appears within a single document.
2. **Document frequency** — how common the term is *across all* documents (single-document frequency vs. corpus-wide frequency).
3. **Document length** — how long the document is (a short document vs. a long, book-like document).
4. **Field boosting** — if the term "machine" appears in the document's **title**, that's more relevant than appearing in the **description**, which is in turn more relevant than appearing in the **content**. This ordering ("title > description > content", drawn on the board as "title > desc > content") is a default, not fixed — "we can define our own field boosting criteria" in a query, e.g. making content matches count for more if desired.

The presenter adds that Elasticsearch's query language, the **Elasticsearch DSL**, is "a JSON-based query language" offering "a lot of features, a lot of parameters" for different kinds of searches.

He explicitly recommends learning depth: "there is a lot of theory behind this... I would suggest just treat it as a tool... just refer to the docs, implement the feature and move on instead of spending too much time understanding the theory" — while noting Elasticsearch's own docs are "a very good place to learn more" if curious.

![Full whiteboard: inverted index example, Elasticsearch built on Apache Lucene, BM25 parameters, and field boosting](images/04_inverted_index_bm25.jpg)
*[~19:00] Whiteboard, fully built out: the "machine"/"learning" inverted-index card example at top; "Elasticsearch → Apache Lucene" underneath; and "BM25" with its four parameters (1. Term frequency, 2. Document frequency, 3. Document length, 4. Field boosting) plus a hand-drawn "title > desc > content" field-boosting diagram.*

## 5. Where Elasticsearch is used: typo tolerance, type-ahead, and the ELK stack [19:08 – 22:04]

Beyond basic text matching, the presenter lists real-world use cases, starting with **typo tolerance**. He demonstrates live on Google: typing "what is trending today" but deliberately mistyping the middle word — spelled "treding" on screen (the auto-captions instead render his spoken description as "treading"). Because of full-text-search capabilities (in a technology similar to Elasticsearch — he notes "we are not sure what exactly the technology Google uses... whether it is Elasticsearch or something proprietary... built on top of Apache Lucene"), Google's **type-ahead interface** infers the intended query and surfaces "what is trending today" as a top suggestion despite the typo. He notes the same type-ahead pattern is used on sites like **Amazon**.

**The ELK stack.** Elasticsearch isn't only used for search/type-ahead features — it's also central to **log management**, via the famous **ELK stack**: **E**lasticsearch, **K**ibana, and **L**ogstash. Elasticsearch is fast at "searching through logs and deriving statistics and visualizing data," so if a company already runs Elasticsearch as part of an ELK stack for log management, "going with Elasticsearch for your full text search based requirements also makes a lot of sense" instead of defaulting to Postgres.

**Decision framing:** if you're building a search-like feature, you have two realistic options — Postgres (which, "as a modern database," now also offers a full text search feature) or Elasticsearch (especially if your company already runs it, e.g. for ELK-based log management).

![Google search demonstrating typo tolerance: "treding" corrected to "trending"](images/05_google_typo_demo.jpg)
*[~20:20] Live Google search box: the presenter has typed "what is treding today" (intentional typo); the browser's own suggestion row shows "what is treding today – Google Search" highlighted, with "what is trending today" and further trending-related completions ("on social media", "in India", "on YouTube", "on X", "on Instagram", "in Kenya", "in USA", "on TikTok") appearing as the inferred/corrected results.*

## 6. Building the benchmark: Next.js + Neon Postgres + Elastic Cloud [22:04 – 27:04]

To make the Postgres-vs-Elasticsearch difference concrete, the presenter walks through a demo project comparing "a traditional Postgres based database and also an Elasticsearch instance." It's a **Next.js**-based project — he's explicit this is only "because LLMs are very good at generating these prototype based applications using Next.js," not because Next.js matters to the concept. To keep the comparison fair, he used:
- **Neon** — a serverless cloud-based Postgres instance
- **Elastic Cloud** — a hosted Elasticsearch instance
- Both instances are located in the **US-West** region, specifically so that "latency because of distance should not be a big factor" in the benchmark.

**Data model.** A Postgres table called `reviews` with three fields, confirmed on-screen in the Neon console: `id` (serial), `review` (text), `sentiment` (varchar(50), positive/negative). The data source is a CSV file of **around 50,000 entries** of review + sentiment ("I have collected it from somewhere, I'm not sure"), with two fields: review and sentiment.

**The populate script (Node.js):**
- Reads the database URL from environment, plus the Elasticsearch address and Elasticsearch API key; throws an error if any are missing.
- Initializes a Neon client and an Elasticsearch client.
- Reads the CSV synchronously (`readFileSync`) into memory.
- **Postgres population:** creates the `reviews` table if it doesn't already exist (`CREATE TABLE IF NOT EXISTS reviews (id SERIAL PRIMARY KEY, review TEXT, sentiment VARCHAR(50))`), truncates and resets the ID (`TRUNCATE TABLE reviews RESTART IDENTITY CASCADE`) to start fresh, filters out any record missing `review` or `sentiment`, then inserts the valid records **in batches of 1,000** (a full 50,000-row insert isn't supported at once by the Neon instance) via a looped parameterized `INSERT INTO reviews (review, sentiment) VALUES ...` statement.
- **Elasticsearch population:** checks whether an index called `reviews` already exists; if so, deletes it to start fresh, then creates a new index with an explicit **mapping**: `review` is of type **`text`**, `sentiment` is of type **`keyword`**. The presenter explains the distinction: `text` means "we don't want to do any kind of discrimination around the different words in the text" (i.e., it gets tokenized/analyzed for full-text matching), while `keyword` means "we want to exactly match that particular word" (exact-match, not analyzed). Valid records are filtered the same way, then **bulk inserted** — all 50,000 records — via the Elasticsearch client's bulk API.

**Verification after running the script:** the terminal logs "50,000 documents inserted to Elasticsearch," and the Elastic Cloud instance's own dashboard confirms **50,000 documents** populated. On the Postgres side, running `SELECT COUNT(*) FROM reviews` in Neon's SQL editor also returns **50,000** rows. "So both the database and the Elasticsearch have been populated successfully."

![Neon Postgres console: reviews table schema (id serial, review text, sentiment varchar(50))](images/06_neon_reviews_table.jpg)
*[~22:44] Neon Console, project "yt-test", Tables view: the `reviews` table with columns `id` (serial), `review` (text), and `sentiment` (varchar(50)), populated with rows of movie/product review text and positive/negative sentiment labels.*

![Populate script: Postgres table creation, truncation, and batched insert](images/07_populate_postgres_code.jpg)
*[~24:49] `populate.js`: reading the CSV, filtering valid records, `CREATE TABLE IF NOT EXISTS reviews (id SERIAL PRIMARY KEY, review TEXT, sentiment VARCHAR(50))`, `TRUNCATE TABLE reviews RESTART IDENTITY CASCADE`, and the batch-of-1000 loop building the parameterized `INSERT INTO reviews (review, sentiment) VALUES ...` query.*

![Populate script: Elasticsearch index creation with field mappings (text vs keyword)](images/08_populate_es_mapping_code.jpg)
*[~26:09] `populate.js`: deleting the existing `reviews` index if present, then `esClient.indices.create({ index: ELASTICSEARCH_INDEX_NAME, body: { mappings: { properties: { review: { type: "text" }, sentiment: { type: "keyword" } } } } })`, followed by the `esClient.bulk({ refresh: true, body })` bulk-insert call.*

![Elastic Cloud "Discover" view showing 50,000 indexed documents](images/09_elastic_cloud_discover.jpg)
*[~26:40] Elastic Cloud, Discover tab, "My Elasticsearch project": the document count reads "Documents (50,000)"; the field list on the left shows the two mapped fields, `review` and `sentiment`, with individual review documents listed below.*

## 7. The API route: streaming both searches side by side [27:04 – 29:34]

The core of the demo app is a single API route (`route.ts`) called once the user types a query and hits enter. It:
- Reads the `searchTerm` from the JSON request body, throwing a bad-request error if it's invalid.
- Opens a `ReadableStream` so that the two searches' results can be **streamed to the front end independently as each becomes available** — deliberately avoiding letting the slower engine delay the faster one's result: "the result timing of the database and the Elasticsearch can be different, and we don't want to delay the result of one because of the other... so that we can immediately see which one is faster and how much time it is taking."
- Runs both searches as parallel async operations (`searchPromises`):
  - **Postgres search:** starts a `performance.now()` timer, then runs
    ```sql
    SELECT id, review, sentiment FROM reviews
    WHERE review ILIKE ('%' + searchTerm + '%')
    ```
    using `ILIKE` "because we want to do a case insensitive search," with `%` wildcards before and after the term "as long as the term is present itself we want to take that result." It builds a result object `{ source: "Postgres (ILIKE)", data: [...], count: pgData.length, latency: (pgEndTime - pgStartTime).toFixed(2), error: null }`, with a catch block reporting `"Postgres search error"` / `"Failed to fetch from Postgres"` on failure.
  - **Elasticsearch search:** calls `esClient.search({ index: ELASTICSEARCH_INDEX_NAME, query: { query_string: { query: '*' + searchTerm.toLowerCase() + '*', fields: ["review"], default_operator: "OR", analyze_wildcard: true } } })` — converting the search term to lower case "to cover as much breadth as possible" and wrapping it in wildcards, "adding some default fields to enhance the search." It builds `{ source: "Elasticsearch (query_string)", data: [...], count: esResponse.hits.total, latency: (esEndTime - esStartTime).toFixed(2) }`.
- Streams each result to the front end as it resolves; the front end just reads the stream as it comes through ("there is nothing to see in the front end side").

![route.ts: the Postgres ILIKE search block with timing and result shaping](images/10_route_postgres_code.jpg)
*[~28:20] `route.ts`: the `// Postgres search` async block — `performance.now()` start, `SELECT id, review, sentiment FROM reviews WHERE review ILIKE ('%' + searchTerm + '%')`, building the `postgresResult: SearchResult` object with `source: "Postgres (ILIKE)"`, mapped rows, `count`, and `latency`, plus the catch block for `"Postgres search error"`.*

![route.ts: the Elasticsearch query_string search block](images/11_route_elasticsearch_code.jpg)
*[~29:00] `route.ts`: the `// Elasticsearch search` async block — `esClient.search({ index: ELASTICSEARCH_INDEX_NAME, query: { query_string: { query: `*${searchTerm.toLowerCase()}*`, fields: ["review"], default_operator: "OR", analyze_wildcard: true } } })`, building `elasticsearchResult: SearchResult` with `source: "Elasticsearch (query_string)"`, mapped hits, `count`, and `latency`.*

## 8. Live benchmark: Elasticsearch vs Postgres ILIKE [29:34 – 32:07]

With both engines populated and the API wired up, the presenter runs the "Database Search Comparison" demo UI live, side by side.

**Query 1 — "laptop":**
- Elasticsearch: **~1 second** ("took around 1 second") — measured on-screen at **1162.38 ms**, **33** results found.
- Postgres (ILIKE): **~3 seconds**, described as "almost 4 seconds, but 3 seconds" — measured on-screen at **3794.65 ms**, also **33** results found.

**Query 2 — "something":**
- Elasticsearch: **500 milliseconds**, "around 8,000 results" — measured on-screen at **530.82 ms**, **8,229** results found.
- Postgres (ILIKE): "still running," taking **around 7.5 seconds** — measured on-screen at **7668.46 ms**, the same **8,229** results (result counts are matched deliberately, since both queries use the same lower-cased, wildcard-wrapped matching criteria — "we just want to show the speed").
- Re-running the same query a second time gives the same pattern: Elasticsearch again around 500ms, Postgres again taking multiple seconds — "even though the number of results [is the] same, the time it takes is significantly larger in a relational database with the ILIKE-based syntax."

**Closing guidance.** For any search-like or type-ahead feature, reach for full text search — either Postgres's own full text search or a tool like Elasticsearch. But the presenter is explicit about where to invest learning time: "knowledge of Elasticsearch is not as important as the knowledge of database... you have to master how to work with databases, how to optimize them, how to understand indexes... because that is something that involves almost 99% of your codebase as a backend engineer." Elasticsearch, by contrast, "is something you can get away with just by copy pasting some snippets from any LLM or any docs" — deeper reading is only needed if you specifically want to optimize it, since "most of the use cases, most of the examples provided in these docs and in these snippets are pretty much more than enough to cover most of the search based use cases."

![Benchmark result: "laptop" query — Elasticsearch ~1.16s vs Postgres ILIKE ~3.79s, both 33 results](images/12_benchmark_laptop.jpg)
*[~29:50] "Database Search Comparison" UI: query "laptop". Postgres (ILIKE) Results — Latency: 3794.65 ms, Found: 33. Elasticsearch (query_string) Results — Latency: 1162.38 ms, Found: 33.*

![Benchmark result: "something" query — Elasticsearch ~531ms vs Postgres ILIKE ~7.67s, both 8,229 results](images/13_benchmark_something.jpg)
*[~30:52] "Database Search Comparison" UI: query "something". Postgres (ILIKE) Results — Latency: 7668.46 ms, Found: 8229. Elasticsearch (query_string) Results — Latency: 530.82 ms, Found: 8229.*

---

## Key takeaways

- A naive `ILIKE '%term%'` query forces the database to linearly scan every row and every text field, character by character — fast enough at thousands of rows, painfully slow at millions, and with no built-in sense of relevance ordering.
- The **inverted index** — the foundational idea behind full-text search since research beginning in the 1960s — flips the problem: instead of scanning content for terms, you pre-build an index from terms to the documents (and positions) where they occur.
- **Apache Lucene** is the inverted-index engine underlying Elasticsearch (and many other full-text tools); Elasticsearch is not the only option — modern Postgres also ships full text search.
- Elasticsearch's relevance ranking uses the **BM25 algorithm**, scoring on term frequency, document frequency, document length, and field boosting (title > description > content by default, but configurable).
- Real-world Elasticsearch use cases go beyond search boxes: typo-tolerant type-ahead (à la Google/Amazon) and the **ELK stack** (Elasticsearch + Kibana + Logstash) for log management and analytics.
- In a controlled benchmark (50,000 reviews, same US-West region for both, Neon Postgres vs Elastic Cloud), Elasticsearch's `query_string` search beat Postgres `ILIKE` by roughly **3–15x** on latency in the two queries tested (1.16s vs 3.79s for "laptop"; 0.53s vs 7.67s for "something"), while returning identical result counts.
- Field mapping matters: `text` fields are analyzed/tokenized for full-text matching (e.g. `review`), while `keyword` fields are matched exactly (e.g. `sentiment`).
- Career framing: master relational databases first (they're "almost 99%" of a backend engineer's codebase); Elasticsearch usage can largely be picked up from docs/LLM snippets unless you're specifically optimizing it.

---
*Method: transcript and chapters via yt-dlp; on-screen whiteboard and demo content located via YouTube storyboard sprite analysis, then captured at native 1920×1080 by downloading the video stream (yt-dlp format 299, 1080p60) and extracting exact frames with PyAV.*
