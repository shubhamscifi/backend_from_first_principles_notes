# Transcript — "15. Full text search using Elasticsearch for blazingly fast search"

Source: YouTube auto-captions (json3), fetched via yt-dlp. Timestamps are `[m:ss]` at the start of each caption line. Text is verbatim ASR output (unedited) except for the normalization notes below.

**ASR quirks normalized only in NOTES.md quotes/prose, left as-is here:**
- "posgress" = Postgres
- "I like" / "ilike" = the SQL `ILIKE` operator
- "lucine" / "Lucion" = Apache Lucene
- "cool text search" = "full text search"
- "Elk stack... Lock stacks" = ELK stack... Logstash
- "textbased search" = "text-based search"
- "val records" = "valid records"
- "postcrist search" = "Postgres search"

---

[0:00] Now imagine this it is 2005 the year
[0:04] 2005 and you are a software engineer and
[0:08] you work basically at a e-commerce based
[0:11] company and the company is rapidly
[0:12] growing because it's 2005 because of the
[0:16] com bubble etc right the company is
[0:18] rapidly growing and you have a task you
[0:21] are a software engineer and you have a
[0:23] task to search through thousands of
[0:25] products your company has around let's
[0:28] say 5,000 products
[0:30] And you have to write a database query
[0:33] to create an API which searches given a
[0:36] user input searches through your
[0:39] database and returns some relevant
[0:41] results. Right? And this is how you
[0:44] write the query for that in a typical
[0:46] relational database based setup. You say
[0:49] select star from products where name is
[0:52] like laptop. So these percentage symbols
[0:55] are for matching any characters that
[0:58] comes before and comes after that.
[1:02] Either it can match name or it can match
[1:05] description. If the keyword laptop is
[1:08] either in name or in description, you
[1:10] return those results. Right? This is how
[1:12] you do a basic search and the customers
[1:15] search for laptop. They get a few
[1:16] results and life is very simple. Now
[1:20] something happens since it is 2005 and
[1:24] because of a lot of companies growth
[1:26] your company also grew and it grew
[1:30] rapidly. Suddenly you had millions of
[1:32] products, right? The the very
[1:35] straightforward I like and the person
[1:38] symbol based search in your relational
[1:40] database query that once returned
[1:42] results in let's say 50 milliseconds.
[1:46] Now it is taking 30 seconds and because
[1:49] of that the your customers are
[1:52] frustrated, your manager is frustrated
[1:55] and everyone is asking you to optimize
[1:57] it and you are clueless. They don't just
[2:01] want to make it faster. They also have
[2:03] more requirements. Requirements like can
[2:07] we make the search smarter. For example,
[2:10] when someone searches for laptop, you
[2:12] want to show the most relevant results
[2:14] faster. For example, let's say someone
[2:16] searches laptop, instead of showing a
[2:18] laptop bag, we want to show a MacBook
[2:21] Pro first, right? So that kind of smart
[2:24] searching, relevancebased searching. And
[2:27] we also have a requirement that
[2:29] customers are there in a hurry during
[2:31] the sale time, right? So instead of
[2:34] writing laptop, they are writing laptop
[2:38] pretty frequently. And we also want to
[2:40] take that into account even though they
[2:42] make typos, customers make typos in
[2:44] their user queries, we still want to
[2:48] return relevant results for laptop
[2:50] instead of laptop, right? We want to
[2:53] make it faster. We want to make it
[2:55] relevant. And we also want to be robust
[2:58] enough that typos cannot break us. And
[3:02] with all these requirements, this is the
[3:05] story of why search engines like elastic
[3:09] search came into place because of all
[3:11] these requirements. And this is what we
[3:13] are going to talk about to get the
[3:15] intuition of it. Your posgress database
[3:18] or whatever relational database that you
[3:20] are using. Now that database is like a
[3:23] librarian. You go to a librarian and you
[3:26] ask a librarian the locations of
[3:28] different different books or different
[3:30] different categories. Right? So your
[3:32] Postgress database is like a librarian
[3:35] who knows exactly where every book is
[3:37] located but it has one fatal flaw. So we
[3:41] have our librarian here. If you ask the
[3:45] location of a random book, then to find
[3:48] that book, the librarian has to look
[3:50] through every single book in every
[3:52] single shelf in the whole library one by
[3:56] one. That is its fatal flaw. So for
[3:58] example, let's say you ask for a book
[4:02] called machine learning. You go to the
[4:06] library and you ask the librarian that I
[4:08] am looking for books about machine
[4:11] learning. Right? So the librarian starts
[4:14] its search. It finds the first book. The
[4:16] first book's name is Harry Potter and
[4:18] the Philosopher Store. And it checks
[4:20] that no, there is no machine learning in
[4:22] this. Moving on. Then it finds that Game
[4:26] of Thrones. Again, there is no machine
[4:28] learning in that title. Moving on. Then
[4:31] it finds a book which is called
[4:32] Introduction to Machine Learning.
[4:34] Finally has a match and it returns that.
[4:37] Now that librarian will continue this
[4:40] process of going through every book one
[4:42] by one in the whole library. Depending
[4:45] on the size of the library, it might
[4:46] take a few minutes to a few hours in in
[4:50] fact a few days if it's a huge library,
[4:53] right? Let's say a library with 10
[4:55] million or 1 billion books. That is one
[4:58] thing. The time it takes to find all our
[5:01] books. The second thing is the librarian
[5:04] has no concept of relevance. And what do
[5:06] we mean by relevance? In the sense that
[5:09] if the librarian finds two books, in one
[5:12] book, the the title name, the name of
[5:16] the book is an introduction to machine
[5:19] learning. And in another book, the word
[5:22] the phrase machine learning is just
[5:24] mentioned in the last page and the topic
[5:27] is something else. But machine learning
[5:28] is just mentioned there. And it returns
[5:31] both of these books in any order it
[5:34] wants, right? It can return the second
[5:36] book which only has machine learning in
[5:39] the last page which is not very relevant
[5:41] and it can return that book first and
[5:43] return the book named an introduction to
[5:45] machine learning second. Even though if
[5:48] you're asking for books about machine
[5:50] learning, we want the first book is
[5:52] titled as an introduction to machine
[5:54] learning first and we might not even
[5:56] want the second book because it is
[5:58] pretty irrelevant in our use case.
[6:01] Coming back to our databases, if you
[6:03] think about the librarian, the example
[6:05] that I talked about just before as our
[6:08] database itself, then a query like this
[6:11] where we use I like which is basically a
[6:14] case insensitive
[6:16] search and using percentage symbol. This
[6:20] is exactly how the librarian looks for
[6:23] books in a huge library. The database
[6:26] has to scan every single row, examine
[6:29] every single text field and perform
[6:31] pattern matching character by character.
[6:34] Now it is thorough. It is going to
[6:36] return results results that are
[6:39] matching. But it is painfully slow and
[6:42] second thing the relevance thing. It
[6:45] does not really know which books which
[6:47] results are more important than others.
[6:50] It returns them in a random order. We
[6:52] might want some results. Some results
[6:55] might be completely irrelevant and some
[6:58] results might be very relevant but they
[7:00] might be in the position of let's say
[7:03] a,000 or 10,000 right the database has
[7:06] no sense of what is the most relevant
[7:08] result okay now coming back to our
[7:10] history since we are talking about 2005
[7:12] around the same time the information
[7:14] explosion happened right there are so
[7:16] many websites being built there are so
[7:19] many servers databases and all these big
[7:22] companies like Google was processing ing
[7:24] billions of web pages it was indexing
[7:26] crawling through them and Amazon as a
[7:29] e-commerce company it was cataloging
[7:32] millions of products and LinkedIn was
[7:34] indexing millions of profiles and these
[7:37] companies they cannot afford to wait 30
[7:41] seconds for search results obviously
[7:44] customers are going to leave the site 30
[7:47] seconds is way too much in our current
[7:49] standard even 2 seconds of delay is
[7:53] considered considered a crazy amount of
[7:55] delay especially when we are talking
[7:57] about latency. Search results have to be
[8:00] very fast. We are talking about
[8:02] milliseconds here, right? So obviously
[8:05] these big companies where they are
[8:07] making millions and millions of dollars
[8:09] every single second. They cannot afford
[8:11] this kind of latency. This will affect
[8:14] their conversion, their user base. So to
[8:18] solve the problem of search the answer
[8:21] came from decades of research. It was
[8:24] not a new problem. There has been
[8:26] countless research in in this field when
[8:28] it comes to textbased search and
[8:31] information retrieval since decades. And
[8:34] computer scientists have been studying
[8:36] how to get the results fast and keep
[8:40] them relevant. and researchers,
[8:42] scientists, computer scientists, they
[8:44] have been investing a lot of time and a
[8:45] lot of effort into it since the 1960s.
[8:48] So the revolution in the idea came from
[8:51] this particular uh key thought or key
[8:55] idea that so instead of searching
[8:57] through the documents in case of the
[8:59] librarian instead of searching through
[9:01] the books the title the content all the
[9:04] books to find the relevant terms what if
[9:08] we flipped the problem. What if we
[9:10] inverse the problem? What if we look at
[9:13] it in a different way? And that was the
[9:16] birth of this key invention, the key
[9:21] idea that changed textbased search
[9:24] forever which is called inverted index.
[9:27] Now this is a very simple concept even
[9:30] though the implementation might have
[9:31] more complicated stuff more mathematics
[9:34] but for a highle understanding it is a
[9:36] very simple concept that we are going to
[9:38] talk about. Coming back to our earlier
[9:40] example where we think about the
[9:42] database as a librarian and we ask the
[9:45] librarian we ask the librarian that we
[9:48] want books related to machine learning
[9:51] right and the librarian goes to every
[9:53] book to search through the title to the
[9:55] content to the description etc etc now
[9:58] coming back to the same problem but this
[10:00] time we look at it using this technique
[10:02] called inverted index and the
[10:05] revolutionary idea here is instead of
[10:08] going through every book and checking
[10:10] the existence of machine learning in
[10:14] those books. What if while storing the
[10:17] books in the shelf when the first time
[10:19] the books arrive, we take all the words
[10:23] in that book and we create an index of
[10:26] those words in a way that for a
[10:28] particular word we can find out that
[10:32] what are all the books where this word
[10:34] is used and also where exactly it is
[10:38] used. For example, let's say we are
[10:40] talking about machine. So machine is
[10:43] used in this book called introduction to
[10:45] machine learning in page 1, 15 and 23.
[10:49] Same way another book called the machine
[10:53] age here it is used on page five on page
[10:58] 89 and another book where coffee where
[11:01] coffee machine manual it is used in page
[11:04] one. Same way for learning introduction
[11:06] to machine learning it has been used
[11:08] three times 1 16 24 even though in a
[11:12] practical scenario for a book called
[11:15] introduction to machine learning the
[11:17] words machine and learning will be most
[11:20] likely used hundreds of times throughout
[11:21] the books. For the sake of this example
[11:24] we are just saying three pages but they
[11:26] are most likely used in hundreds of
[11:28] pages. Same way learning to cook it's
[11:31] used in two places and deep learning
[11:34] fundamentals it's used in three places.
[11:37] Now we have this index which we call
[11:39] inverted index. So instead of going
[11:42] through the content and finding the
[11:43] terms we have the terms and through the
[11:46] terms we find the content. We just
[11:48] inverted the search. That's why it's
[11:50] called inverted index. And this
[11:53] technique, this technique of inverted
[11:55] index, this is the thing that powers
[11:59] elastic search, a very famous tool. When
[12:02] we are talking about full text search,
[12:05] elastic search, elastic search also has
[12:07] an history. It is not a completely new
[12:09] invention. It makes use of this
[12:12] technology which is called Apache
[12:15] lucine. This is the key technology, the
[12:18] key uh inverted index based technology.
[12:21] which elastic search and a lot of other
[12:24] tools. Elastic search is not the only
[12:26] cool text search tool. In fact, these
[12:28] days even relational databases like
[12:30] posgress also have support for full text
[12:33] search. So, elastic search is not the
[12:35] only tool. We have also have a lot of
[12:37] other tools full text search based tool
[12:39] which most of them make use of this
[12:41] underlying technology called Apache
[12:43] Lucion which is primarily the inverted
[12:46] index based text search technology. Now
[12:49] that is one key concept. Now that we
[12:51] have this inverted index, the librarian
[12:53] can just refer to this. We say machine
[12:56] learning, they can see that machine is
[12:58] used in all these books and learning is
[13:00] used in all these books. This is the
[13:02] first thing the librarian and the
[13:04] database. We are talking about both of
[13:05] these things here just to make it more
[13:08] intuitive. We are talking about
[13:09] librarian but you can think about
[13:11] database when we say librarian. Now the
[13:13] librarian is faster but there is another
[13:17] advantage and a huge advantage which is
[13:19] relevance. So from these results we can
[13:22] see that for the term machine it is used
[13:25] in three places. Now as I said in a book
[13:28] called introduction to machine learning
[13:29] this term machine is most probably used
[13:31] in hundreds of places but for this sake
[13:33] of this example it's used in three
[13:35] places and for the book the machine age
[13:41] it is used in two places. Now the
[13:43] elastic search technologies and tools
[13:46] like elastic search they also have this
[13:47] feature called relevance scoring we
[13:50] don't have to understand how actually it
[13:52] works understanding is good uh it is
[13:55] definitely good to understand the
[13:58] underlying architecture but again if you
[14:01] just want to make use of the tool and
[14:03] build a service then you can easily
[14:05] refer to docs take the example and just
[14:08] use it just have to know that if you
[14:09] have a use case like this go with
[14:11] elastic search or full text search from
[14:13] posgress whatever your typical tech
[14:15] stack is but you don't have to
[14:17] completely understand all the
[14:19] technologies what is happening behind
[14:20] the scenes how the index works how the
[14:22] scoring works etc it's it's pretty
[14:24] complicated and unless you are writing
[14:27] another library about elastic search or
[14:29] creating alternative to elast elastic
[14:32] search all that knowledge is not going
[14:34] to help you a lot as long as you know
[14:36] the best practices how to do certain
[14:37] stuff that's pretty much enough now
[14:39] coming back elastic search also has this
[14:42] concept called relevant scoring which
[14:44] means that it can check the term machine
[14:48] is present in page one in the title of
[14:51] the book that fact itself that the term
[14:55] is present in title it gives a
[14:58] significant boost to its relevant score
[15:01] now this is the most relevant book for
[15:04] our query since the term is present in
[15:07] the title again after that we also see
[15:10] that it is present present three times
[15:13] throughout the book. Now that is again
[15:15] another significant relevance booster.
[15:18] It is present in the title and it is
[15:20] present in more frequent places. Those
[15:23] two things because of those two things
[15:25] this result is came on top. Same way for
[15:29] this book the machine age it is present
[15:32] in the title. So that is one relevant
[15:34] scoring but it is not as frequently
[15:37] used. So that's why it is coming in the
[15:39] second place. Same for the third thing.
[15:42] It is present in the title but it is
[15:44] very less frequently used. So that's why
[15:47] we got it in the third place. And same
[15:48] logic for this term also. So as you can
[15:51] see using a tool like elastic search can
[15:56] make the experience of search fast and
[15:59] also give you this additional advantage
[16:01] of relevance based results. We just
[16:03] don't want any result that matches your
[16:06] query. You want the most meaningful
[16:08] result and elastic search tools like
[16:10] elastic search give you that feature.
[16:12] Now it has an algorithm called the BM25
[16:17] algorithm. As I said there is a lot of
[16:20] theory behind this. If you are
[16:23] interested you can learn more about it.
[16:25] But I would suggest just treat it as a
[16:27] tool. Whenever you want to use it just
[16:30] know that if I have a use case like this
[16:32] I have to go with elastic search. then
[16:34] just refer to the docs, implement the
[16:35] feature and move on instead of spending
[16:38] too much time understanding the theory.
[16:40] But again, if you are curious then it's
[16:43] great if you want to learn more then
[16:45] elastic search docs is a very good place
[16:48] to learn more about these things. So
[16:50] this algorithm that it uses the BM25
[16:53] algorithm it has different different
[16:56] parameters to sort the results. So one
[16:58] thing that we already talked about is
[17:01] the term frequency. How often the term
[17:04] machine appears in the document. How
[17:07] often if we consider this book as a
[17:09] document in elastic search all the a
[17:12] single entity is called a document. It's
[17:14] a JSON document kind of like MongoDB. So
[17:18] the first category if we see it is term
[17:22] frequency which checks that how often a
[17:24] particular term is present in a
[17:26] document. And the second category is
[17:30] document frequency which checks that how
[17:33] common is the term machine across all
[17:35] documents. Right? This is in a single
[17:37] document and this is across all
[17:39] documents. Third one document length
[17:41] which checks basically how long a
[17:43] particular document is. If it is a short
[17:45] document or a long book like document
[17:49] then another thing is field boosting.
[17:51] Now if you have worked with elastic
[17:54] search before then field boosting
[17:56] feature is something that we use a lot.
[17:58] Field boosting basically means that this
[18:00] term machine if it appears in the title
[18:03] then that is more relevant as compared
[18:06] to it appearing in the description and
[18:09] it appearing in the description is more
[18:10] relevant as compared to it appearing in
[18:13] the content. Let's say for a particular
[18:15] book we have a title then that is more
[18:19] relevant than the description and that
[18:22] is more relevant than the content. So if
[18:26] a term appears in the title that is more
[18:29] relevant than it appearing in the
[18:30] description and that is more relevant
[18:32] than it appear in the content. That is
[18:34] what we call as field boosting. And
[18:37] while making a search query we can say
[18:40] we can define our own field boosting
[18:42] criterias. We can say that if it appears
[18:45] in the content then that should be more
[18:47] relevant. So we can alter these things.
[18:49] It's not fixed. It's upon us. The
[18:52] elastic search DSL the the language that
[18:55] we use. It's a JSON based query language
[18:58] and it offers a lot of features a lot of
[19:01] parameters to do different kinds of
[19:03] search and using that we can extract
[19:06] different different kinds of results. So
[19:08] there are different use cases when we
[19:10] are using elastic search. Apart from a
[19:12] just basic text matching the first one
[19:15] is of course the typo tolerance let's
[19:19] say. So I will show you an example. So
[19:22] we want to make Google search. Now this
[19:25] is a very good example. We are not sure
[19:27] what exactly the technology that Google
[19:29] uses whether it is elastic search or
[19:31] whether it is something proprietary that
[19:33] Google has built on top of Apache Lucen
[19:36] but it is a technology similar to
[19:38] elastic search and you can build an
[19:40] interface like this which is called a
[19:41] type ahead interface uh using elastic
[19:44] search right we have this in websites
[19:47] like Amazon where you type something and
[19:49] you get results I want to search what is
[19:52] trending today so I start to write what
[19:55] is So I already got a lot of results.
[19:58] Now these results are scored in
[20:01] different different parameters that
[20:02] depends on Google. But I want to show
[20:04] something else. I want to search what is
[20:07] trending today. So instead of writing
[20:09] trending, what if I write treading?
[20:12] Trending today. So as you can see, we
[20:16] wrote what is treading today. We
[20:19] intentionally made a typo. But because
[20:23] of this pull text search based
[20:26] capabilities of tools like elastic
[20:28] search they can derive from the context
[20:30] that there is a typo and what is
[20:33] trending today is the most likely
[20:36] intended query of the user right and
[20:38] this is a major advantage of using a
[20:41] technology like elastic search full text
[20:43] search based technology for these kinds
[20:45] of experiences like typos and all right
[20:48] so if you are building a search like
[20:53] feature in your backend application then
[20:55] you have two options you can go with
[20:57] posgress now posgress as a modern
[21:00] database it also offers a full text
[21:02] search feature so you can go with
[21:05] posgress or if your company already uses
[21:07] elastic search now elastic search is a
[21:10] tool is not just used for these kinds of
[21:13] features like type ahead and full deck
[21:15] search elastic search is a very famous
[21:17] tool which is also used in the domain of
[21:20] log management
[21:22] So there is this very famous stack
[21:25] called ELK stack. So if we look for Elk
[21:28] stack, Elastic Search, Kibana and Lock
[21:31] stacks. All these three technologies
[21:33] combined a very famous stack for
[21:35] managing logs etc. Right? Since elastic
[21:38] search is very fast in searching things,
[21:41] searching through logs and deriving
[21:44] statistics and visualizing data etc etc.
[21:47] There is a very famous use case of
[21:50] elastic search. So if your company
[21:52] already has elastic search as a part of
[21:54] elk stack for log management then going
[21:57] with elastic search for your full text
[21:59] search based requirements also makes a
[22:01] lot of sense instead of going with
[22:02] posgress. Let's go through an example of
[22:05] the difference between a traditional
[22:07] database search and an elastic search
[22:09] based search. I have a project here. It
[22:12] is a nextjs based project. There is no
[22:14] reason for creating it in nextJS just
[22:16] that LLMs are very good at generating
[22:18] these prototype based applications using
[22:21] nextJS. That's why I went ahead with it
[22:23] instead of writing my own in any other
[22:25] language. In this project basically we
[22:27] have a UI like this where we are
[22:29] comparing we are executing query and
[22:32] running that query in a traditional
[22:34] posgress based database and also a
[22:38] elastic search instance. To keep it
[22:40] fair, I have created a project in neon
[22:43] serverless cloud-based posgress instance
[22:45] and a project in elastic cloud right and
[22:49] both the instances are situated in the
[22:52] region of US- west. So latency because
[22:56] of distance should not be a big factor
[22:58] in our test which or kind of benchmark
[23:01] that we are going to do just now. But
[23:03] before that I just want to explain what
[23:05] I have done in this project for the
[23:06] purpose of the demo. I created a table
[23:09] called reviews in a posgress database in
[23:11] the neon posgress database where the
[23:14] table has three fields one ID one review
[23:17] is a text field and one sentiment is
[23:19] positive or negative that is the
[23:22] database table then going to this script
[23:25] which populates our database and our
[23:29] elastic search index I have this very
[23:31] big CSV file it is around 50,000 entries
[23:36] of review and sentiment. I have
[23:39] collected it from somewhere. I'm not
[23:41] sure. So, it has two fields. It has a
[23:44] review and it has a sentiment that
[23:47] whether it is a positive review or
[23:48] negative review, right? And it has
[23:50] 50,000 entries. And we want to insert it
[23:52] first into our database and our elastic
[23:54] search index. So, what am I doing? What
[23:57] I'm doing here in the populate script is
[24:00] it's a NodeJS script and I'm taking the
[24:03] database URL from environment and
[24:06] elastic search address and the elastic
[24:09] search API key right if any of them are
[24:12] not present I'm throwing an error then
[24:14] we initialize the clients for the
[24:16] database we start in neon client and for
[24:21] the elastic search we start in elastic
[24:24] search client is where we are building
[24:26] the clients
[24:27] Then we read the data from CSV. We are
[24:30] just doing a read file sync and we are
[24:32] reading the data and storing it in this
[24:35] variable. Then first we populate the
[24:39] Postgress instance. This is our script
[24:42] to run which basically says that if this
[24:45] table is not already existing then
[24:47] create a table. But since I have already
[24:49] run this migration once the table
[24:51] already exists this part does not really
[24:54] run. Then we are just resetting the ID
[24:56] field so that we start fresh. Then we
[24:59] are doing some kind of filteration so
[25:01] that we have both the review and the
[25:03] sentiment field. If it does not have it,
[25:05] we're just filtering it out. Right? Then
[25:08] we have valid records then we start
[25:10] inserting them in batches. Since
[25:12] inserting them all at once has a
[25:14] limitation in the neon instance. We are
[25:17] inserting them in batches. So we are
[25:20] creating a batches of thousand and we're
[25:23] looping through those batches and we are
[25:24] just doing a normal insert statement
[25:27] insert into reviews review and sentiment
[25:29] and just in the values we are just
[25:31] inserting the review and the
[25:33] corresponding sentiment and we are
[25:35] executing the query here. That's the
[25:37] database part. Then we are populating
[25:40] the elastic search if the index exists
[25:43] or not. We are checking first whether
[25:45] this elastic search index which is
[25:47] called reviews exist or not. If it
[25:49] already exists, we are deleting it since
[25:51] we want to start fresh. If if it does
[25:53] not exist, then here we are creating an
[25:56] index. And in the inside that index,
[25:58] here is how we map the fields. We're
[26:01] saying that we have two fields. Review,
[26:03] which is of type text, and sentiment,
[26:06] which is of type keyword. Text basically
[26:08] means that we don't want to do any kind
[26:11] of discrimination around the different
[26:14] words in the text. But keyword means
[26:16] that we want to exactly match that
[26:17] particular word. Now again we are
[26:19] checking the val records by the present
[26:21] of both the fields. Then we are doing a
[26:23] bulk insert of all the 50,000 records in
[26:26] the elastic search. So I have gone ahead
[26:28] and run this script. You can see here
[26:32] 50,000 documents inserted to elastic
[26:34] search etc. And if we check in our cloud
[26:39] instance, you can see that in our
[26:41] elastic search cloud instance, we have
[26:43] 50,000 documents here all populated.
[26:46] Same for our neon uh database. So if we
[26:50] come here in the SQL editor, if we run
[26:52] this query, select count star from
[26:53] reviews, then we get this value that
[26:55] 50,000, which means that we have 50,000
[26:57] rows in our reviews table. So both the
[27:00] database and the elastic search have
[27:01] been populated successfully. Then what
[27:04] am I doing here? This is the key part,
[27:06] not the UI. UI is pretty generic. The
[27:08] route. This is basically the API
[27:11] endpoint which we call once the user
[27:13] types something and hits enter runs the
[27:16] query. This is the API we call. So what
[27:18] exactly were we doing here? We are
[27:20] taking the search term from the JSON and
[27:23] if there is something wrong with it, we
[27:25] just threw a bad request error and we
[27:27] are starting a stream because the result
[27:29] timing of the database and the elastic
[27:33] search can be different and we don't
[27:36] want to delay the result of one because
[27:39] of the other. That's why as the results
[27:41] are available to us, we are just
[27:44] streaming it to our front end so that we
[27:46] can immediately see which one is faster
[27:48] and how much time it is taking. Right?
[27:50] For that we are just starting a new
[27:52] stream here. And this is our posgress
[27:55] search. And what are we doing? We are
[27:57] just starting a timer to track how much
[27:59] time it took to run the query. And this
[28:01] is the query that we are running. Select
[28:03] these three fields from reviews table
[28:06] where review is like this search term as
[28:09] I have already shown in the just a while
[28:12] back. This is how we typically do a
[28:14] search in a relational database. We use
[28:17] I like because we want to do a case
[28:18] insensitive search to cover more uh
[28:21] breadth and we put the percentage sign
[28:25] before and after the term to say that we
[28:28] it does not matter what character comes
[28:30] before it and after it as long as the
[28:32] term is present itself we want to take
[28:34] that result. Then we have this query and
[28:37] we are just running it and taking all
[28:40] the information that comes with it and
[28:41] we are just sending the result. End
[28:44] result is the function which actually
[28:46] streams the data to our front end as the
[28:48] data is available. Right? Second,
[28:51] elastic search. Same thing we are doing.
[28:53] We are running a search through the
[28:55] elastic search index. We have the index
[28:58] name here which is reviews and we are
[28:59] searching a query string. In the queries
[29:02] the search term we are converting it to
[29:05] lower case to cover as much breadth as
[29:08] possible. And whatever characters that
[29:11] come before and after it, we are taking
[29:13] that and we are adding some default
[29:15] fields to enhance the search. Again, we
[29:18] are running it. We are executing the
[29:20] result and returning whatever that data
[29:21] comes with it. And as a response, we are
[29:24] saying that we are returning the stream
[29:27] of response as it becomes available. And
[29:30] in our front end, we are just reading
[29:32] that response as it comes through.
[29:34] Right? There is nothing to see in the
[29:35] front end side. Now, moving on. This is
[29:38] a demo. So let's say I want to run a
[29:42] query for the keyword laptop. Now laptop
[29:45] and let's say I hit search. This is our
[29:48] elastic search results, right? How much
[29:50] time it took? It took around 1 second.
[29:54] And our database search it took around 3
[29:57] seconds. Almost 4 seconds, but 3
[29:59] seconds. Now run something else. Let's
[30:02] say let's say something only. and we hit
[30:06] search and elastic search results is
[30:09] already ready in 500 milliseconds and it
[30:12] found around 8,000 results. And our
[30:15] database also found the same number of
[30:17] results because to keep it fair, we are
[30:20] kind of keeping the search criteria the
[30:23] same by converting it to lower case and
[30:26] matching any characters that come before
[30:27] and after. Because in this demo, we just
[30:30] want to show the speed, right? Even if
[30:33] we run it one more time again our
[30:35] elastic search results is here in 500
[30:37] milliseconds and our postcrist search
[30:40] results is still running and it took
[30:42] around 7.5 seconds for the database
[30:46] results to come even though the number
[30:47] of results same the time it takes is
[30:50] significantly larger in a relational
[30:54] database with the I like base syntax so
[30:57] this is what I wanted to show where you
[30:59] have a use case of any kind of search or
[31:01] type ahead
[31:02] things like that you go ahead with full
[31:05] text search you can go with posgress
[31:07] full case full text search or elastic
[31:09] search a tools like elastic search right
[31:11] there's something as a backend engineer
[31:13] you should have in your arsenal you
[31:15] don't have to master it or anything it
[31:17] is knowing the knowledge of elastic
[31:19] search is not as important as the
[31:21] knowledge of database knowledge of
[31:23] database is something you absolutely
[31:25] have to master you have to master how to
[31:28] work with databases how to optimize them
[31:30] how to understand indexes is every
[31:32] single part of it because that is
[31:34] something that involves almost 99% of
[31:37] your codebase as a backend engineer. But
[31:40] elastic search is something that you can
[31:42] get away with just by copy pasting some
[31:44] snippets from any LLM or any docs. Now,
[31:48] of course, if you want to optimize, you
[31:50] have to read a little more into it. But
[31:53] most of the use cases, most of the
[31:55] examples provided in these docs and in
[31:57] these snippets are pretty much more than
[31:59] enough to cover most of the search based
[32:02] use cases. That's pretty much all about
[32:04] full text search, full text search, and
[32:06] elastic
