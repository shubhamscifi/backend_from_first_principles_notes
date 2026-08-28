# Transcript — 20. Backend Security: Everything You Need to Know

Auto-generated captions (YouTube), timestamps in [m:ss]. See NOTES.md header for a list of ASR transcription quirks/misspellings.

```
[0:00] Today I want to talk a little about
[0:03] security. I don't have to mention this
[0:05] but from the name you can derive that
[0:08] security of an application and in our
[0:11] context security of a backend
[0:13] application is one of the most important
[0:16] things that you as an engineer should be
[0:18] aware of. I'm not saying that all the
[0:20] other topics that I covered in this
[0:23] playlist are not important, but security
[0:26] is something which if you don't pay a
[0:28] lot of attention to has a lot of
[0:31] destructive effects on your application.
[0:33] Destructive financially and when it
[0:36] comes to your business, when it comes to
[0:37] your resources and in turn everything
[0:40] boils down to money and finance. But
[0:42] security itself is a huge domain. You
[0:46] can talk about different aspects of
[0:48] security depending on which context
[0:50] you're talking about. We can talk about
[0:52] browser security which will talk a lot
[0:54] about HTML and your cookies, local
[0:56] storage, all these different components
[0:58] where vulnerabilities can arise. We can
[1:00] also talk about your network security
[1:04] which means the transition layer with
[1:06] the HTTP, HTTPS and your encryption,
[1:10] compression all these components come.
[1:12] We can also talk about server security.
[1:15] I'm not talking about backend security
[1:17] where we are only concerned about our
[1:20] app our particular code base and our
[1:23] particular process which will be running
[1:25] inside an operating system. When I say
[1:27] server security I mean the operating
[1:29] system in itself when we deploy a
[1:31] backend code in a server we deploy our
[1:34] particular application which runs in a
[1:37] process inside an operating system. So
[1:40] that operating system itself has a
[1:42] security context. You can talk about
[1:44] that also. And obviously we can also
[1:47] talk about our back end which means all
[1:50] the vulnerabilities that can arise
[1:53] because of our app because of the code
[1:56] that we have written in our back end.
[1:58] And if you start to tackle and if you
[2:02] start to discuss security in all these
[2:04] context, it quickly goes out of the
[2:07] scope. You don't need to know all these
[2:10] things about security. Of course, it is
[2:12] always better if you are aware of these
[2:15] things. If you are interested in these
[2:17] things, there are a lot of reading
[2:18] materials that you can find with just a
[2:20] simple Google search. But for this video
[2:23] where we mostly talk about practical
[2:26] things where we mostly talk about things
[2:29] that are in the context of backend
[2:31] engineering. In this context we have to
[2:35] limit ourselves to a particular set of
[2:38] vulnerabilities a particular set of
[2:40] rules that we should follow to ensure
[2:42] security of our application. And the
[2:44] last thing that I want to mention before
[2:47] we start this video is the aim the
[2:50] purpose of this video is not to teach
[2:52] you all the different fancy security
[2:55] techniques in one video so that you can
[2:57] just go ahead and implement all of them
[2:59] in your application starting from
[3:01] tomorrow. That is obviously not going to
[3:03] happen. As I have mentioned security is
[3:05] a vast domain and you have to do a lot
[3:08] of reading yourself. You have to do a
[3:10] lot of research. We have to build the
[3:12] mindset to build a truly secure
[3:15] application. That sentence itself does
[3:17] not make any sense because no
[3:19] application can ever be truly secure. As
[3:22] technology evolves, as our libraries
[3:24] evolve, as our programming languages
[3:25] evolve, there will always be security
[3:28] vulnerabilities. But anyway, we have to
[3:30] try our best. So the purpose of this
[3:32] video is not to teach you fancy security
[3:34] techniques. As I have already mentioned
[3:36] in my authentication and authorization
[3:39] video, the goal of this video is to make
[3:42] you paranoid about your application,
[3:44] about the code that you write and give
[3:47] you a mindset to always keep security in
[3:51] the back of your head whenever you are
[3:53] creating any kind of application. So
[3:55] that is the purpose that is the goal of
[3:57] this video. Of course, we are going to
[3:58] talk about a lot of security threats, a
[4:01] lot of security based techniques to
[4:03] prevent all these threats. We'll also
[4:05] look at a few demos to understand how it
[4:08] works on code level etc etc. But again
[4:11] if I miss some major component when it
[4:14] comes to security if I miss talking
[4:16] about a major threat or some best
[4:19] practice then as I've said security is
[4:22] huge and as long as you are able to get
[4:26] this mindset that always keep security
[4:28] at the back of your head whenever you
[4:30] are writing code then I will consider
[4:32] this video as successful. So with that
[4:35] we can start. One of the things that I
[4:37] have thought a lot about structuring
[4:39] this video is I don't want to list and I
[4:43] don't want to talk about a fixed list of
[4:47] very abstract vulnerabilities because
[4:49] that never works. Instead what I want to
[4:53] do is I want to give you a glimpse of
[4:55] how to think like an attacker. I don't
[4:59] want to use the word hacker because
[5:01] there is a lot of cringe already
[5:03] associated with the word. So we are
[5:05] going to use the word attacker for this.
[5:07] And the fact is these attackers, people
[5:11] who wish harm upon your application in
[5:14] any way possible, they don't really care
[5:17] about the framework, the library, the
[5:20] programming language that you have
[5:22] written. They only care about this one
[5:25] question. The question is where did the
[5:28] developer make an assumption? That is
[5:30] the most important question and we are
[5:33] going to pay a lot of attention to this
[5:35] question to find out why this question
[5:37] is so important especially in the
[5:39] context of security because every single
[5:42] vulnerability that we are going to talk
[5:45] about in this video it all comes down to
[5:48] that single thing. A developer assumed
[5:51] that the input coming from the user
[5:53] coming from the front end would be
[5:56] clean. Or they assumed that the user was
[6:00] who they said they were. Or they assumed
[6:03] that the request that they are receiving
[6:05] on their server on their back end was
[6:08] coming from their front end the front
[6:11] end that they are supposed to serve. And
[6:14] they assume that no one would open the
[6:16] network tab like this. and no one will
[6:19] just take a look at the network calls
[6:22] and no one will try to modify the
[6:25] parameters. Of course, these assumptions
[6:27] they feel reasonable when you are
[6:29] building under deadline, right?
[6:31] Especially in startups, there is always
[6:33] a deadline. You want to ship features as
[6:36] fast as possible. You want to meet the
[6:39] client's requirements as fast as
[6:41] possible. In that environment, it is
[6:43] perfectly reasonable to make all these
[6:46] assumptions because you are always
[6:48] thinking in the happy path. The user
[6:51] will always fill the form correctly, the
[6:53] way that you are expecting them to. They
[6:56] will always click the right buttons and
[6:58] they will always navigate your app the
[7:02] way they are meant to. But unfortunately
[7:05] attackers again people who wish harm
[7:08] upon your application they don't use
[7:10] your app the way you want them to. They
[7:13] try to poke at every single boundary.
[7:16] They try to modify. They try to break
[7:18] every single input and they try to guess
[7:21] every one of your assumptions. So by the
[7:24] end of this video, you'll have a mental
[7:26] model for thinking about security that
[7:29] will stick with you regardless of what
[7:32] language or framework that you're using.
[7:35] It can be Go, it can be Python, it can
[7:37] be NodeJS, it can be Rust, does not
[7:39] matter. You'll always start questioning
[7:42] this question which is what could go
[7:45] wrong here in terms of security every
[7:48] time you write code. With that, let's
[7:50] jump into our first kind of attacks that
[7:53] I want to talk about, which are say
[7:56] injection attacks. Now, injection
[7:58] attacks, I'll come back to why we are
[8:00] calling them injection attacks, but they
[8:03] have been around for decades now. And
[8:06] and they're still very common and they
[8:08] all share the same root cause. And once
[8:12] you start looking at the root cause,
[8:14] once you start understanding the root
[8:16] cause, you'll start understanding an
[8:18] entire category of vulnerabilities. So
[8:22] let's start with a very fundamental
[8:25] truth, a very fundamental fact which is
[8:28] your application speaks multiple
[8:31] languages. So if let's say this is our
[8:35] app and let's say here we have database
[8:40] and this side we have browser and in
[8:44] this side let's say we have operating
[8:46] system. We have our app let's say this
[8:49] is our backend application and at all
[8:52] times we have to imagine that our
[8:55] application speaks multiple languages
[8:58] for multiple contexts. When our app, our
[9:02] back end tries to query some data, tries
[9:05] to insert some data, tries to delete
[9:07] some data, any kind of interaction with
[9:10] data, it tries to speak to a database,
[9:13] right? It is a kind of interaction and
[9:15] for that it uses the language SQL. Same
[9:18] way assuming that our back end also
[9:21] deals with sending static assets like
[9:24] JavaScript or HTML or CSS, then it also
[9:27] speaks these languages, right? HTML and
[9:30] CSS and whenever our back end needs to
[9:35] perform some task in the context of
[9:37] operating system let's say it wants to
[9:39] open some kind of file which deals with
[9:42] the system calls which are governed by
[9:44] the operating system then it speaks the
[9:48] language of shell shell script if you're
[9:50] aware of so of course there will be
[9:53] other categories here depending on how
[9:55] big your back end is but the point is at
[9:58] all times Your back end speaks multiple
[10:00] languages in multiple contexts and each
[10:03] one of these languages. They have their
[10:06] own grammar and their own set of special
[10:10] characters, their own way of separating
[10:12] commands from data. And this is where
[10:15] most of the vulnerabilities come from.
[10:18] Let's say we are as a user, we are here
[10:21] because we interact with our back end
[10:24] through browsers, right? Here is a user.
[10:27] Most of the time the vulnerabilities
[10:29] arise because a user speaks one
[10:32] language. Let's say this is HTML,
[10:34] JavaScript and CSS because we mostly
[10:37] talk to browsers, right? Whenever a user
[10:40] speaking one language tries to cross the
[10:43] boundary of another language from
[10:45] starting from here, we interacted
[10:48] through browsers and the browser
[10:49] interacted with our back end. And when
[10:52] this language tries to cross the
[10:54] boundary and starts entering this
[10:57] boundary or this boundary in those cases
[11:00] mostly vulnerabilities appear and we'll
[11:02] talk about what we call them but skill
[11:04] injection excss attacks these are one of
[11:07] the examples of when vulnerabilities
[11:10] arise because of one user crossing the
[11:13] boundary from one language to another
[11:15] because the input from the user in one
[11:17] particular language they can mean some
[11:20] kind of special command some kind of
[11:22] special character in the other language
[11:25] and that is the root cause of most of
[11:27] these injection based attacks. So let's
[11:29] talk about one of the most dangerous and
[11:32] also common injection attacks which is
[11:35] SQL injection. Okay, for this let's
[11:38] imagine a simple login page. We have a
[11:41] login page here. We have the email
[11:43] field. We have the password field and
[11:45] this is running in our browser. This is
[11:48] governed by our browser. This is our
[11:50] front end and this is going to talk to
[11:53] our server which in turn is going to
[11:56] talk to our database DB. This is our
[11:59] setup. The user enters the email and the
[12:03] password. Your server receives these two
[12:06] fields email and password. It makes a
[12:09] request to your database to find if the
[12:12] user exists for this and it checks
[12:15] whether the password is matching or not.
[12:17] If it does then it returns a response
[12:20] right very straightforward. Now what we
[12:22] want to do we want to zoom in on what
[12:25] exactly is the database query here. So
[12:28] let's say this is the database query
[12:30] that got executed. This is the database
[12:34] query. If you are familiar with SQL that
[12:37] is great. It is a very straightforward
[12:39] SQL query. We want to fetch all the
[12:41] users whose email is matching this
[12:44] particular user input. whatever we are
[12:46] receiving from the user. But if you are
[12:48] not familiar with SQL, this basically
[12:51] means that our server is asking our
[12:53] database that give me the user with this
[12:56] particular email address, whatever email
[12:58] address that the user has sent us
[13:00] through our front end. If the developer
[13:02] who is building this query by
[13:04] concatenating strings here the way that
[13:08] is done here by concatenating strings
[13:11] taking the query template and just
[13:14] dropping the user input here inside the
[13:17] query then we have a huge problem. Now
[13:20] to understand that problem let's first
[13:23] discuss the happy path. As I have
[13:26] already mentioned, most of the times we
[13:28] assume the happy path. The users are
[13:30] going to act like the way we are
[13:33] expecting them to. So let's first do
[13:35] that. The user comes, let's say the
[13:38] user's email address is Alice
[13:40] atgmail.com.
[13:44] They type their email and they type
[13:46] their password or whatever the password
[13:48] is and they send it to our server. Now
[13:51] given this particular SQL query, we
[13:55] paste it here. When our server receives
[13:58] this particular email address, what we
[14:01] do? We take this email and we inject it
[14:04] here. Now this will become Alice
[14:07] whatever@gmail.com.
[14:09] The server constructs this particular
[14:11] SQL query. It sends to our database and
[14:13] the database is able to find a user with
[14:16] this particular email. It returns it and
[14:18] the server finds the user and allows the
[14:20] user to login. Right? That is our happy
[14:23] path. Everything works perfect. We don't
[14:25] have to worry about anything. Now let's
[14:27] talk about not so happy path which is
[14:30] the attempt of our attacker. So instead
[14:33] of typing a very valid email, what the
[14:37] attacker does? They do something like
[14:39] this. They type a single quote. Then
[14:42] they type the word or. Then a space.
[14:46] Then another single quote. Inside there
[14:48] is one. Another single quote. Equals to
[14:50] another single quote. There is one.
[14:53] Another single quote. Then hyphen
[14:55] hyphen. This is the input that the
[14:58] attacker types in the email field and
[15:00] they send it to our server. Now what
[15:03] happens? As usual, the server takes this
[15:05] input and inserts it into this whatever
[15:09] template that it is constructing for the
[15:12] database query. In order to understand
[15:14] this, let's go to a DB explorer which
[15:18] will be much clearer. This is our
[15:20] template for the first case when we are
[15:23] talking about our happy path. This is
[15:25] what it becomes. Let's add a colon here
[15:29] and here select star from users where
[15:32] email this becomes let's comment this
[15:35] out just for our reference and this
[15:39] becomes after constructing the query
[15:42] becomes alisgmail.com
[15:45] this was our happy path same way let's
[15:48] copy template and paste it here now
[15:51] let's talk about what the attacker did
[15:54] after constructing the query this is
[15:56] what the query will become. We already
[15:59] had a pair of single quotes here which
[16:01] was added by the server. Now what
[16:03] happens inside that we concatenate
[16:06] whatever the input that we're receiving
[16:08] for the email. Now what the attacker did
[16:10] first they typed a single quote single
[16:12] quote then space let's type space it was
[16:17] or then single quote 1 equals to single
[16:22] code 1 then space hyphen hyphen. Right?
[16:26] This becomes our final query. When we
[16:29] take this this whole thing and we insert
[16:32] inside our template where we fetch the
[16:36] user information. In order to test this
[16:38] out, let's go ahead and create a table
[16:41] called users. Users, it will have two
[16:44] columns. Let's call the first one name
[16:47] with the data type text and the second
[16:49] one will be email. Again, text. Let's
[16:51] end the statement here and let's go
[16:54] ahead and run it. This table is created.
[16:56] Now let's insert some data into this
[16:59] table. Insert to users name email. The
[17:04] values will be first set is going to be
[17:08] Alice with the email alice atgmail.com.
[17:12] The second set will be the name Bob with
[17:16] the email Bobgmail.com.
[17:19] Okay. End this with a semicolon. And
[17:22] let's run this. We have inserted two
[17:24] rows and if we do a refresh here and
[17:27] check in our users table. Let me try to
[17:31] increase the font for this data table.
[17:34] Let's make this yeah should be fine.
[17:37] Padding also
[17:40] sidebar also. Let's increase it. And a
[17:43] little bit of padding. This is too much.
[17:46] Anyway, this should do it. Let's make
[17:48] this a little bigger. Great. Now we have
[17:51] a users table with two users named Alice
[17:54] and Bob with the email alice@gmail.com
[17:57] and bobgmail.com. Now going back to our
[18:00] SQL query. If we run this query, this
[18:03] particular query, let's go ahead and run
[18:05] this. We are getting this particular row
[18:08] as a result. Since we are saying give us
[18:11] all the users from the users table where
[18:14] email matches this exact string which is
[18:17] alice@gmail.com. That's why we are
[18:19] getting this row with all the columns as
[18:21] a result. Now this one is our malicious
[18:23] query which if you go back to our board.
[18:26] This was our template and what it does
[18:29] it takes the user input and inserts it
[18:32] in between a pair of single quotes. And
[18:35] since the user passed this particular
[18:38] statement which is single quote or 1
[18:40] equals to 1 and hyphen hyphen we take
[18:43] that and insert it into our template.
[18:46] This is what the query becomes. And what
[18:49] happens if we run this? Let's go ahead
[18:51] and run this. We got all the rows in our
[18:54] users table. Both Alice and Bob, even
[18:56] though the user did not pass any email,
[18:59] but they were able to get a list of all
[19:02] the users in our database including
[19:04] their email address. Now let's
[19:06] understand what exactly happened here.
[19:08] Starting from our template, our query
[19:11] template. This is what it is in the
[19:13] first part which is select star from
[19:16] users where email equals to single
[19:18] quote. Okay. And opening single quote.
[19:20] After this point, this is the user's
[19:23] input. This is what gets dropped in. And
[19:26] if we take a look at this input, the
[19:29] first character is a single quote. And
[19:32] since the first character is a single
[19:34] quote, what it does? It closes this
[19:36] particular pair. Since we already had a
[19:40] single set of single quote and combined
[19:43] with the single quote coming from the
[19:46] malicious input. Now this pair is
[19:48] complete. Now what this statement
[19:50] becomes? This statement becomes select
[19:52] star from users where email equals to an
[19:55] empty string. This is the first part of
[19:57] the statement which is a complete logic.
[19:59] We want to fetch all the emails from our
[20:03] database where email equals to an empty
[20:05] string. Of course, email will not be an
[20:07] empty string in our database, but that's
[20:09] what leads us to our second part of the
[20:12] statement. Then we have an or statement.
[20:14] And as the name suggests, or simply
[20:17] means either this or this, right? This
[20:20] first part is the left side of or and
[20:23] this one is the right side of or. So
[20:25] let's take a look at the right side of
[20:27] or. We have one equals to one. not one
[20:30] as a number one as a character since
[20:32] they are inside single quotes which
[20:35] basically says that is the string one
[20:37] equals to the string one and the answer
[20:40] is obviously yes so this part of the
[20:42] statement becomes true and then there is
[20:45] another clever part which is two hyphens
[20:48] and we use two hyphens in SQL to comment
[20:50] out whatever comes after that in that
[20:53] line and since we have a pair of hyphens
[20:56] here whatever comes after this which is
[20:58] a single quote that gets commented out.
[21:01] If they did not provide this pair of
[21:04] hyphens, then this will throw an error
[21:06] because there's an extra single quote
[21:08] here which obviously creates a syntax
[21:11] error in SQL. Now what happens to our
[21:13] final query? This part was the left part
[21:16] of the or and this is the right part of
[21:18] the or. Now if you translate it into
[21:21] English what it means what it is trying
[21:24] to say is return me all the users from
[21:27] our database whose email is empty string
[21:29] which is obviously false or when 1
[21:32] equals to 1 which is always true since
[21:35] one part of the or statement is true.
[21:38] This whole statement becomes true. That
[21:40] is the clever part of this injection.
[21:42] And since this whole statement becomes
[21:44] true this part executes. Now essentially
[21:47] what it becomes if we come here let's
[21:50] say we copy this and we paste it here.
[21:53] Let's say comment it out. If we take
[21:56] this statement this whole statement and
[21:58] make this true and we close it and we
[22:01] run this then we get all the rows in our
[22:04] database from the users table. And if
[22:07] you want to shorten it even a little
[22:10] more since this is only a true condition
[22:13] here which is a constant rule, we can
[22:15] take this also and paste it here. Let's
[22:18] comment this out. And we can just go
[22:20] ahead and remove this part. And if you
[22:23] run this select star from users which
[22:25] returns all the users from our database.
[22:27] So the idea behind writing this
[22:30] malicious input is tricking our string
[22:33] concatenation logic into taking a set of
[22:36] characters which when combined with our
[22:39] string combined with our SQL template
[22:42] which is selecting a set of users from
[22:43] our database that creates a constant
[22:46] true condition which in turn makes the
[22:49] whole statement exclude the where part
[22:52] and it essentially becomes select star
[22:54] from users. That's why the attacker is
[22:57] able to get all the users from our
[23:00] system with this input with just a
[23:03] single set of malicious characters. The
[23:06] characters themselves are not malicious.
[23:08] When combined with our SQL template,
[23:11] they become malicious with just this set
[23:14] of characters. They were able to fetch
[23:16] all the users from our databases. And
[23:19] since in our case, the users table only
[23:22] has name and email. But in a production
[23:25] database, users table usually has a lot
[23:28] of fields. Fields like hashed,
[23:30] passwords, addresses, phone numbers, and
[23:33] lot of sensitive user informations. But
[23:35] that is still not as harmful as the next
[23:39] one. So imagining the same statement,
[23:42] the same SQL template. Let's get rid of
[23:45] this and let's remove the comment here.
[23:48] Instead of passing this, what if they
[23:52] changed their command and made it more
[23:54] harmful? What they can do? So let's
[23:57] remove this part. This is our
[23:59] essentially the template. Whatever the
[24:01] user passes, we are embedding it inside
[24:04] this. So starting from here, let's say
[24:06] they again did the same trick which is
[24:09] passing a single quote. Now this part is
[24:12] complete. So whatever they pass in the
[24:15] next part that becomes their primary
[24:18] attack command and after this let's say
[24:21] they passed a semicolon then they passed
[24:25] this drop table users and then another
[24:29] semicolon then again hyphen hyphen so
[24:32] that this part gets commented out and it
[24:35] does not throw a syntax error or there
[24:38] are no other conditions after this
[24:40] statement which is messing with their
[24:42] attack command. Now tracing this part
[24:45] what it essentially becomes if you can
[24:48] guess which is very straightforward.
[24:49] This part of the query is obviously
[24:52] select star from users where email uh is
[24:54] an empty string. That part is not going
[24:56] to become true because email is not
[24:59] going to be an empty string because
[25:00] usually we have a not null constraint on
[25:03] our email fields. But this part, this
[25:06] statement when it's executed, this
[25:09] completely deletes the users table from
[25:11] our database. We'll talk about how to
[25:14] mitigate this. Of course, the first
[25:15] obvious thing is parameterized queries
[25:18] which we'll talk about just after this.
[25:20] But the second obvious prevention for
[25:22] this is usually in our application code
[25:24] in our backend code when we establish a
[25:27] connection to our database to interact
[25:29] with our database to perform operations
[25:31] like create update delete and insert
[25:35] etc. The credential that we use the user
[25:38] and password with which we connect to
[25:40] our database that user should only be
[25:43] given permissions for DML queries which
[25:47] means data manipulation queries. data
[25:49] manipulation queries as in insert
[25:51] queries, update queries, delete queries.
[25:54] These statements which are called DDL
[25:56] queries which is data definition
[25:58] language which can alter or delete
[26:00] actual tables from our database. Of
[26:03] course, when we run this, this will
[26:05] return a successful response which is an
[26:08] empty set of rows. But this part will
[26:11] never run which means our users table is
[26:13] not going to get deleted. And the reason
[26:16] as you can see the query one returns
[26:18] okay but our users table even if you do
[26:21] a refresh it's still there and the data
[26:23] is still present and the reason it did
[26:25] not run was because we pasted this
[26:27] inside our DB explorer which is table
[26:30] plus and it was not from an actual
[26:33] program table plus whatever driver since
[26:35] it's proprietary we do not know exactly
[26:38] what database driver they use for
[26:40] postris but most of the modern drivers
[26:43] they have all these safety mechanisms so
[26:45] that they by default block these
[26:48] backtoback SQL statements. So only the
[26:51] first one runs. This one gets disabled
[26:53] because SQL injection has been a classic
[26:56] vulnerability since decades. A lot of
[26:59] tools, a lot of drivers and database
[27:02] ecosystem tools. They have a lot of
[27:04] safety mechanisms to disable behaviors
[27:07] like that. But if you're using some
[27:09] older version of a database driver or a
[27:12] database driver which does not have all
[27:14] these security mechanisms then this
[27:16] statement will actually work and your
[27:18] users table will get deleted. And
[27:21] judging by this pattern you can already
[27:24] imagine an attacker with the correct set
[27:27] of skills and intentions. They can do a
[27:30] lot more creative attacks lot more
[27:33] damage to your wagon and your database.
[27:36] uh they can do things like use union
[27:39] statements to extract data from other
[27:41] tables, other sensitive tables like
[27:43] payment information. They can also use
[27:46] database specific functions to read
[27:48] files from your server's file system.
[27:51] And in some configurations, they can
[27:53] also execute operating system commands
[27:56] to the database. So there is a lot of
[27:59] attack surface here. That's the reason
[28:01] SQL injection has been one of the most
[28:04] destructive vulnerability since decades.
[28:07] Now going back to our initial
[28:09] explanation of what exactly is an
[28:12] injection attack mentioned that
[28:14] injection happens when languages cross
[28:18] other languages boundaries inside a
[28:20] ecosystem ecosystem of browsers,
[28:23] servers, databases and other tools. Now
[28:26] looking at our SQL query, if we apply
[28:29] that theory here, SQL or SQL, it is a
[28:33] language where certain characters have
[28:36] special meaning. The single quote here
[28:39] we use to represent a string. Whatever
[28:42] comes inside a single quote, a pair of
[28:44] single quote, that is treated as a
[28:46] string. The semicolon here that is used
[28:49] to separate two different statements. If
[28:52] a semicolon comes inside an SQL
[28:54] statement, that means that statement is
[28:56] over and the next statement starts
[28:59] executing. The double dash here, this
[29:01] means whatever comes after that will be
[29:04] treated as a comment and SQL will not be
[29:06] executing whatever command is there
[29:09] after the double dash. Same way keywords
[29:12] like or, drop, where, all these things
[29:15] they have a specific meaning. And when
[29:17] we concatenate our SQL string or SQL
[29:21] template with whatever coming directly
[29:24] from user input there what we're saying
[29:26] that we are trusting that the input does
[29:29] not contain any of these special
[29:30] characters which is of course asking for
[29:32] a lot and it is an impossible situation.
[29:36] Even if the user input is not malicious,
[29:39] we cannot guarantee that a benign user,
[29:42] a user who is clueless, they will not
[29:44] type all these special characters inside
[29:46] the input box. We are just assuming that
[29:49] it's all data. And that is the essence
[29:51] of all injection attacks. This part that
[29:55] we treated as data and this part which
[29:58] was supposed to be code but due to the
[30:02] overlapping meanings of special
[30:04] characters this thing also became a part
[30:07] of our code which was supposed to be our
[30:10] data. So in a way if you want to explain
[30:14] the meaning of injection attacks it all
[30:17] boils down to this confusion between
[30:19] code or data treating data is code or
[30:23] code as data that's where a lot of
[30:26] injection based attacks are born from.
[30:29] So how do we actually fix this? The
[30:32] answer to that is parameterized queries
[30:35] and they're also called prepared
[30:36] statements. And this is how they look.
[30:39] If we take this statement and copy it
[30:42] here, instead of doing this string
[30:44] concatenation where we are taking two
[30:46] single quotes and we are just pushing
[30:48] whatever comes from the user inside this
[30:51] pair of single quotes, instead of doing
[30:53] this, what if we remove this whole thing
[30:56] and we wrote something like dollar one
[31:00] and while we are executing this whole
[31:02] thing, what we do usually, so let's say
[31:05] we store this whole thing inside a
[31:08] variable on statement equals to this
[31:11] whole thing and we also add a pair of
[31:14] quotes here whether single quote or
[31:16] double quote that's on you and your
[31:19] language and while executing what we do
[31:22] we have a DB instance or a pool instance
[31:25] whatever do we have let's call it
[31:28] something like DB and we call an execute
[31:31] method whatever your uh database driver
[31:34] offers or a query method a debuted query
[31:36] a pass the statement in the first
[31:39] parameter. In the second parameter, we
[31:41] pass the slots. Whatever slots that are
[31:44] supposed to go inside this query. I'll
[31:46] explain that in a bit. Let's say here we
[31:49] pass the user input. Okay. Now, let's
[31:52] make this a little bit bigger. Let me
[31:55] change the color of this and also the
[31:57] color of this so that we can
[31:59] differentiate what is the actual query
[32:00] and what is the code. Let me write.
[32:02] Okay. Now the whole idea of
[32:05] parameterized query is to separate the
[32:08] query from the user data. The user data
[32:11] in the sense whatever data that we are
[32:13] receiving dynamically during runtime
[32:15] during the execution of our program the
[32:18] data that we do not have the knowledge
[32:21] of while we are writing the code or
[32:23] while our code is compiling. So instead
[32:25] of building one string with everything
[32:28] mashed together, we send two things to
[32:30] our database. Here if you take a look
[32:33] this is our DB instance pool instance
[32:35] whatever you want to call it. This part
[32:37] will differ from language to language
[32:39] from FMA to framework. So this part we
[32:42] will ignore the syntax we'll ignore.
[32:44] Let's focus on this part. This practice
[32:47] is usually common between all kinds of
[32:49] drivers and all kinds of ORMS. So you'll
[32:52] be able to relate this statement. Okay.
[32:54] Now focusing on our actual query
[32:57] template or our actual query statement.
[33:00] the first part from starting from here
[33:02] to here. Previously where we were
[33:04] concatenating this part with the user
[33:07] input what we did we wrote our first
[33:09] part as it is as it was before select
[33:12] star from users where email equals to
[33:14] dash. Okay this part contains no user
[33:16] data. This usually contains the tables
[33:19] that we are selecting from whatever
[33:21] conditions that we are checking and
[33:23] whatever operations that we are
[33:24] performing things like update etc. And
[33:27] in this case this is a select statement.
[33:29] no user data whatsoever. The second part
[33:31] comes where we have a slot or the actual
[33:34] values or the place the slot or the
[33:38] empty box where the user data will go
[33:40] eventually and we call these parameters
[33:43] because parameters in the programming
[33:45] language jargon means a slot where
[33:48] eventually data will be pushed in.
[33:50] Eventually data will be filled in. Now
[33:52] that we have our statement ready, we
[33:54] have a slot reserved here. When we
[33:57] actually execute this statement, we pass
[34:00] these two things to our database. The
[34:02] first part, we pass this whole
[34:04] statement. The statement that our
[34:06] database is supposed to execute. In the
[34:09] second parameter, we pass the actual
[34:11] value. So this user input, this might be
[34:14] coming from a query parameter from our
[34:16] HTTP endpoint. Now we take that and we
[34:20] directly inject it here. And this in
[34:23] turn will be injected in this parameter.
[34:25] this query parameter or this empty slot
[34:28] and if we take this statement let's
[34:31] paste somewhere here with the color this
[34:34] so eventually this statement becomes
[34:38] this thing whatever data whatever user
[34:40] data whatever data that we pass into a
[34:42] parameter now this in turn becomes this
[34:46] which is let's say the user typed alice
[34:49] atgmail.com
[34:52] right this is what the query becomes in
[34:55] At the end, the database takes this
[34:57] part, this statement, and it knows that
[35:00] since it encountered a phrase where
[35:02] there is a dollar sign in front of the
[35:05] phrase, it is treating this part as a
[35:07] slot. And what it did, it took the
[35:10] second argument that we passed into the
[35:13] query function. It took that and it
[35:15] injected that into this into this slot.
[35:17] Now if you ask what is the difference
[35:19] between this method and the previous
[35:21] method where we were concatenating
[35:23] string which was more intuitive and
[35:25] which was more easy in fact the
[35:28] difference is when the database
[35:30] construct this query by taking our
[35:33] statement and all the arguments this
[35:35] part whatever it inserts into this slot
[35:38] this is purely treated as data. There is
[35:41] no confusion between data and code which
[35:43] is usually the source of all kinds of
[35:45] injection attacks. Now that possibility
[35:48] is gone because if we take the initial
[35:51] malicious statement this whole thing
[35:53] let's say we take this whole thing. So
[36:06] now let's take our malicious example for
[36:10] our user input. Let's say the attacker
[36:12] came and passed this whole thing which
[36:14] is supposed to be a malicious input and
[36:17] we took that particular user input and
[36:20] this time we are using parameterized
[36:22] queries instead of doing string
[36:24] concatenation. We took that input and we
[36:27] passed our database the query template
[36:30] which is this part and the user input
[36:32] which is this part and our database in
[36:35] turn constructs this whole statement.
[36:37] Now what is the difference? Unlike
[36:39] before when the database encounters this
[36:42] single code it does not try to confuse
[36:46] between code and data it does not treat
[36:48] it as a actual single quote which is
[36:51] going to merge with the existing single
[36:53] code and it will complete one part of
[36:55] the statement. That will not happen.
[36:57] This will not be a complete statement
[36:59] because whatever comes inside the slot
[37:02] it is treated purely as data or in
[37:05] simple language it is treated purely as
[37:07] a string. No part of this data will be
[37:11] confused as a command. And that is why
[37:14] this whole thing is now just a garbage
[37:17] string. Since this is clearly not an
[37:19] email, this will not return any kind of
[37:22] row from our database. And also since we
[37:25] are using parent queries, it will not be
[37:28] able to harm our database in any way
[37:30] possible. Of course, you can argue that
[37:33] this particular string this should not
[37:35] have reached up to this point where we
[37:38] are executing a statement for an email
[37:41] with this particular structure. Usually
[37:43] in our validation layer, we should catch
[37:45] these kind of strings which means if a
[37:47] string does not have a structure of an
[37:50] email then the validation layer should
[37:52] throw an error saying that this does not
[37:54] look like an email. This just a random
[37:56] garbage string. So it will not reach up
[37:59] to this point. But even if for some
[38:01] reason your validation layer is weak or
[38:04] is not as strict, if it did reach up to
[38:07] this point, then the our database driver
[38:09] will take care of that. Nowadays, every
[38:11] single database driver in every language
[38:14] supports these parameterized queries. In
[38:16] fact, every OM also uses them by
[38:19] default. The only way to be vulnerable
[38:22] is to deliberately if you intentionally
[38:24] bypass all this safety by building raw
[38:27] strings by yourself which does not even
[38:29] make sense or is convenient in any way
[38:31] possible. That is only when you'll be
[38:33] subjected to all these different kinds
[38:35] of attacks and vulnerabilities. So that
[38:38] is your advice for the first kind of
[38:40] injection attacks which is SQL
[38:42] injection. Always use parameterized
[38:43] queries. Even though this has become
[38:45] such a common practice that I did not
[38:47] have to cover this anyway most people
[38:50] use OMS and OMS by default use
[38:53] parameterized queries and even if you
[38:55] use SQL raw strings the database drivers
[38:59] also encourage you and make it as easy
[39:01] as possible to use parameterized
[39:03] queries. This has become such a common
[39:05] vulnerability that this did not need
[39:07] covering. But still if you wanted to
[39:09] understand why this particular type of
[39:12] injection attack has been so destructive
[39:14] for so many decades then this part would
[39:16] be helpful to you to understand what
[39:18] exactly your database driver does by
[39:20] using these parameterized queries. Now
[39:23] some of you might be thinking I use
[39:25] MongoDB or any other kind of NoSQL or
[39:29] document database and since I don't
[39:31] write SQL I am safe and I don't have to
[39:34] worry about user inputs which is
[39:36] obviously again not true in MongoDB also
[39:40] queries are represented as JSON like
[39:43] objects and when you want to find a user
[39:46] by email in a similar situation like
[39:49] this you create an object with an email
[39:51] field and the value that you're
[39:53] searching for. And the problem is that
[39:56] MongoDB query objects can also contain
[39:59] operators. Things like not equal
[40:01] operator, the greater than operator, the
[40:03] exist operator, and many other kinds of
[40:06] operators. And these operators are
[40:08] specified as nested objects with special
[40:11] keys starting with the dollar. So a
[40:13] normal query might say find where email
[40:16] equals to this string value. But if the
[40:19] attacker can control not just the value
[40:22] but the structure also they can pass an
[40:24] object with the not equal operator. So
[40:27] if your application takes a JSON input
[40:30] from the user and passes it directly to
[40:32] the database query even though that is
[40:34] an obviously stupid thing to do and no
[40:36] one in their same mind will do it but
[40:39] still if you were to do it an attacker
[40:41] can inject these operators. So that's
[40:44] also something you have to be wary of.
[40:46] Even if you use NoSQL as your database.
[40:48] Of course, if you use MongoDB or NoSQL
[40:51] database in the first place, then you
[40:53] have bigger concerns than worrying about
[40:55] security. On the same note, there is a
[40:58] different type of attack, a different
[41:01] type of injection attack which is called
[41:04] command injection attack which works
[41:06] pretty much the same as an SQL
[41:09] injection. But the attack target is
[41:12] instead of your database systems or your
[41:14] backend system, it is your operating
[41:17] system. In an SQL injection attack, what
[41:19] happens? You have an SQL query template
[41:22] and you take user input without proper
[41:26] caution and without proper techniques.
[41:29] You just add or concatenate the user
[41:31] input with your SQL query and pass that
[41:34] as code instead of treating it as data.
[41:37] The same kind of thing happens in
[41:39] command injection where instead of an
[41:41] SQL string you have a operating system
[41:45] command can be a system command or it
[41:48] can be some CLI program that you call
[41:50] for an example let's say you have a web
[41:54] service have a web app where you ask
[41:57] users to upload images and that image in
[42:01] turn goes to your web server where you
[42:04] have to process that image process ing
[42:07] can be of any type. Let's say you can
[42:10] let's say the request may be to compress
[42:12] that image or maybe the request is to
[42:16] resize the image. It can be of any type
[42:18] depending on what you're providing. So
[42:20] your web server takes that image but in
[42:23] order to resize that image or compress
[42:26] that image etc. What do you do? You use
[42:28] a CLI application or a CLI tool.
[42:31] Something like FFmp is a very popular
[42:34] tool for any kind of image or video
[42:37] processing. So what you do in your
[42:40] backend code after you get the user's
[42:43] file in your handler you execute a OS
[42:47] function which in turn calls this CLI
[42:50] tool which is fmmppg and there are some
[42:52] arguments here something like what is
[42:54] the height what is the etc etc whatever
[42:57] arguments usually fmmppg takes and in
[43:00] the end there is a slot or there is an
[43:02] option to specify the output image file
[43:05] name something like output dot jpg. Now
[43:09] for this what you're doing you are
[43:12] taking users input for the name of the
[43:14] output file. So the user has the
[43:16] capability to define what is going to be
[43:19] the name of the output file or the input
[43:21] image. So what you do you just take the
[43:24] user's input and pass it into your whole
[43:27] command. So which in turn becomes the
[43:29] above command which is fine as long as
[43:32] it is a genuine input. But let's say you
[43:36] are invoking the same command mpg height
[43:39] 120 width
[43:42] 220 something like this and in the end
[43:45] you're let's say hyphen o and you
[43:47] specify the file name here what you're
[43:49] doing you're passing the user's input as
[43:52] it is and in this case if the user
[43:54] inputs something like this semicolon rm
[43:58] - rf/ this whole thing becomes the
[44:02] command now so this thing executes But
[44:04] when it encounters a semicolon, this is
[44:07] a complete command. And starting from
[44:09] this, this is going to be executed. And
[44:12] of course, we all know the destructive
[44:14] effects of RMRF/
[44:16] which is deleting your whole root
[44:19] folder. The attackers can also get
[44:21] creative. They might use pipes to
[44:23] redirect the output to a different or
[44:26] more destructive command. They might
[44:28] also use amperands to run commands in
[44:31] the background which might work as a
[44:34] spyware in your system in your server
[44:37] system because each shell whether you
[44:39] are using ZSH or fish or bash whatever
[44:43] shell that you use each shell has its
[44:45] own set of special characters and escape
[44:47] sequences and someone who has the skill
[44:50] they can do proper research and come up
[44:54] with more creative exploits for your
[44:56] system. And the fix for this is similar
[44:58] to the SQL injection fix which is just
[45:01] separate the command from its arguments.
[45:04] Most of these languages the system
[45:06] languages or languages that enable you
[45:08] to interact with your operating system
[45:10] whether it is NodeJS or Go or Python
[45:13] whatever language that you're using.
[45:15] They all have these functions that take
[45:17] the command this part as one parameter
[45:20] and the arguments in this case the
[45:24] output file name that in a different
[45:26] parameter and these functions these
[45:28] functions that are provided by your
[45:30] programming languages or your framework
[45:32] they pass these arguments the arguments
[45:35] that are coming from the user directly
[45:38] to the process without them going
[45:40] through your shell interpreter when the
[45:43] user's input is passed directly to the
[45:46] shell interpreter that is treated as
[45:49] code. As we have already mentioned, all
[45:51] these injection attacks happen when our
[45:54] workflow, our system confuses data with
[45:56] code or code with data. So in order to
[45:59] prevent that situation, when we use
[46:01] proper functions provided by our
[46:04] programming languages, these command
[46:05] injections can be avoided because these
[46:08] functions they inject whatever users
[46:11] data directly into the process when the
[46:12] program is already running. Instead of
[46:14] interpreting the programmatic meaning of
[46:18] the user's input, they treat it directly
[46:20] as string. So that was a different type
[46:23] of injection attack which is called
[46:24] command injection. Now let's try to
[46:26] summarize the injection attacks. This is
[46:28] the mental model that applies to pretty
[46:31] much all the injection attacks. Whenever
[46:33] you are passing user input, whatever
[46:36] coming from your user that they type in
[46:39] their keyboard or paste it, whatever
[46:41] user input that you are getting in your
[46:44] server, which is another system, the
[46:46] system where the user types is the
[46:48] browser and that travels to your system,
[46:51] which is the operating system of the
[46:53] server or your backend system, whatever
[46:56] programming language or framework that
[46:57] you're using. When that happens, whether
[46:59] that is SQL or NoSQL or shell commands,
[47:03] HTML, LDAP, XML or anything else,
[47:06] whatever you can imagine, you have to
[47:08] ensure that the user input is purely as
[47:12] data. It should never be treated as
[47:15] something that can be executed,
[47:17] something that can be interpreted. And
[47:19] the safest way to do that is to use
[47:22] APIs, use functions, use methodologies
[47:26] that enable you to separate structure
[47:30] from the data, separate code from the
[47:32] data, which in our case when we talked
[47:33] about SQL injection, they are
[47:35] parameterized queries. And in case of
[47:38] command injection, they are argument
[47:40] arrays which are provided by your
[47:42] programming languages or your
[47:44] frameworks. Something that you should
[47:45] never do is doing all these kinds of
[47:48] dangerous or sensitive operations using
[47:51] string concatenations or using template
[47:53] strings by mixing user input with the
[47:56] control syntax. So the thing to be
[47:59] paranoid of that I mentioned in the
[48:02] first part of this video is whenever
[48:04] you're building a string that will be
[48:06] interpreted by another system and that
[48:09] string also includes any kind of user
[48:12] input you have to stop and think more
[48:15] about it and always try to find a
[48:17] parameterized alternative to that and
[48:19] most of the time it almost always
[48:22] exists. Next let's talk about
[48:24] authentication. We have already covered
[48:26] authentication and authorization and a
[48:28] lot of aspects of that in the
[48:31] authentication authorization video. But
[48:33] in this part in this section of this
[48:35] video we are going to look at
[48:38] authentication and authorization by
[48:40] keeping vulnerabilities in our mind by
[48:43] thinking about where the weaknesses
[48:45] might be where people usually mess up.
[48:47] So to give a brief authentication is
[48:50] basically the process of verifying the
[48:53] identity of your user to finding out
[48:56] which row exactly in your database in
[48:58] the users table associates with this
[49:01] user who is trying to currently access
[49:03] your system. That is basically the
[49:05] question that we are trying to answer.
[49:07] Every time we are talking about
[49:09] authentication, if you get
[49:11] authentication wrong, the malicious user
[49:14] or the attacker, they can impersonate
[49:16] your users. They can access their
[49:18] private data. They can take actions on
[49:20] their behalf and they can also steal
[49:23] their money. If you are dealing with any
[49:25] kind of payment related operations and
[49:28] these kinds of vulnerabilities, the
[49:30] account takeover kind of vulnerabilities
[49:32] we see every day in real world. So there
[49:35] are a couple of obvious thumb rules that
[49:38] we can follow where typical
[49:40] vulnerabilities arise so that we can
[49:43] avoid as back end engineers these kinds
[49:45] of issues in our systems. But before we
[49:48] dive into the technical details, I have
[49:51] an advice. uh since we are talking about
[49:54] authentication and authorization if you
[49:56] can avoid implementing authentication
[49:59] yourself and here I'm not talking about
[50:02] avoiding implementing your own
[50:04] cryptography algorithms etc. I mean in
[50:07] the general sense if you can avoid
[50:10] implementing the whole authentication
[50:11] flow at least in your production systems
[50:14] then you should definitely go for it. If
[50:16] you have the budget, if you have the
[50:19] approval of your company for the budget
[50:22] of taking an authentication and
[50:24] authorization provider, then that is
[50:26] always a good move because the obvious
[50:29] benefits even if you think beyond
[50:32] security. The first thing it saves you a
[50:35] lot of time. Of course, when your
[50:37] service finally scales to thousands of
[50:40] users or millions of users, you are
[50:42] going to see your authentication
[50:45] provider sending you invoice bills of
[50:47] thousands of dollars. But by the time
[50:50] you reach millions of users, you most
[50:52] probably have a revenue source. So you
[50:55] can anyway handle the ollated bills. But
[50:58] as I was saying, the first benefit of
[51:01] taking an O provider is the amount of
[51:04] time saved and in the amount of money
[51:07] that you can save on your developer
[51:09] salary. Because to get the whole
[51:12] authentication and authorization flow,
[51:14] right? And when I say the whole
[51:16] authentication and authorization flow, I
[51:18] don't mean a very simple JWT verify and
[51:23] storing the token in your cookie and
[51:25] verifying it. That simple flow is
[51:27] obviously something that you can
[51:30] implement. There are LLMs that can
[51:32] definitely implement them for you and
[51:34] there is not a lot of difficulties or
[51:38] weaknesses when it comes to security in
[51:40] that flow. But when we are talking about
[51:43] production systems, it is much more
[51:45] complicated than that and the scope is
[51:47] not as clear as that. Most of the time
[51:50] when we are talking about the whole
[51:52] authentication and authorization flow in
[51:55] production systems we generally prefer
[51:58] stateful authentications by stateful
[52:00] authentication I mean we can keep track
[52:03] of all the devices where the user has
[52:05] currently logged in and if the user
[52:08] wants they can immediately revoke the
[52:11] sessions of all these devices at once or
[52:14] if we want we as the provider of the
[52:17] service as the provider of the system he
[52:19] can revoke all the sessions of the user
[52:21] from all the devices and log them out.
[52:23] We have the capability for that. So that
[52:26] kind of capability, that kind of setup
[52:28] is called a stateful authentication. If
[52:30] you want to learn more about stateful
[52:32] authentications, stateless
[52:34] authentication, you can revisit the
[52:36] authentication and authorization video.
[52:38] But if we want to provide a stateful
[52:40] authentication workflow to our users,
[52:43] the things start getting more
[52:45] complicated because the setup is not as
[52:47] straightforward as signing a JWT,
[52:50] sending the JWT and the front end
[52:52] storing it in cookie and your server
[52:53] verifying it with each request. When we
[52:56] talk about stateful authentication,
[52:57] there is databases involved. There are
[52:59] caches involved like radius. Then you
[53:02] have to think about what is the best
[53:04] place to store users permission. Then
[53:06] you have to think about timeouts. Then
[53:09] as I talked about you also have to think
[53:11] about all these revoking mechanisms.
[53:13] Revoking from your cache, revoking from
[53:15] your database, right? That is just one
[53:17] part of the equation which is stateful
[53:19] authentication. Then comes the social
[53:22] authentication like sign in with Google
[53:24] that we see in pretty much all the
[53:26] professional SAS services or your
[53:29] service consers. Then sign in with
[53:31] GitHub. Mostly all these services, SAS
[53:34] services, a production SAS service. It
[53:36] generally provides two three social
[53:38] providers something like Google or sign
[53:40] in with GitHub, sign in with Twitter
[53:43] whatever. So for that you have to
[53:45] implement oath flows yourself oathflow
[53:48] not just in your back end also in your
[53:50] front end with the redirect mechanism
[53:53] for a very good and very smooth user
[53:56] experience. Once that is out of
[53:58] question, now you have to also implement
[54:01] the system so that your email and
[54:04] password based authentication which when
[54:06] we are talking about stateful
[54:08] authentication which is directly
[54:10] concerned with this this is directly
[54:13] connected to your social provider
[54:15] authentication which is your oathflow
[54:17] which means let's say I sign in to your
[54:20] service with my email which is 1mail.com
[54:25] some sample email and my password
[54:28] something like password. It's ironic
[54:31] since we are talking about security in
[54:33] this video but anyway for the sake of
[54:34] this example let's say your password is
[54:36] password. Now you as a user sign up to
[54:39] my service using this credential and you
[54:43] frequently sign into the service using
[54:45] these credentials. So one day what you
[54:47] do you sign in instead of your
[54:50] credentials which is email and password
[54:52] you try to sign in with Google with the
[54:54] sign in with Google button. When that
[54:56] happens, your oath system should be
[54:58] capable enough that it can connect your
[55:02] email credential flow with your oath
[55:05] flow which is sign in with Google flow
[55:06] so that it does not treat this user even
[55:09] though they have the same email as a
[55:11] different user just because they used a
[55:13] different method of sign in. Right? That
[55:14] is another problem. And I can go on and
[55:17] on about a lot of not problems but
[55:20] inconveniences. Inconveniences which
[55:24] your developers are going to spend weeks
[55:27] on or you are going to spend weeks on if
[55:30] you are a solo developer or you are
[55:32] building your own project. Of course you
[55:34] can go ahead and cut corners in a lot of
[55:36] these things that is anyway going to
[55:38] compromise with your security or b with
[55:41] your user experience. You have to make a
[55:43] trade-off on either of these. every time
[55:45] you cut corners. So with all these
[55:47] things, the argument always comes down
[55:49] to this. Use a O provider. They take
[55:52] care of all these things. The modern
[55:55] providers like clerk, they also provide
[55:57] arbback permissions, a lot of other
[55:59] stuff like advanced security stuff they
[56:01] take care of. Of course, these services
[56:04] they might also have user experience
[56:06] issues. They might also have
[56:08] vulnerabilities in future. But they are
[56:11] a security company. Their whole service
[56:13] is surrounded around authentication and
[56:16] security. So they have a dedicated
[56:19] security team which thinks about
[56:21] security 24/7. They handle edge cases
[56:24] that you will not think of and they will
[56:27] respond to new kinds of attacks that
[56:29] come in the market very quickly since
[56:32] they are spending 24/7 on finding out
[56:35] and fixing different different bugs or
[56:37] vulnerabilities and all these things
[56:39] that I talked about the different
[56:41] inconveniences that you have to face as
[56:43] a developer they have already fixed this
[56:45] and with just a few buttons and with an
[56:48] API key you can provide worldclass user
[56:51] experience to your users for
[56:52] authentication. and also worldcl class
[56:54] security. So in my opinion, it's always
[56:57] worth it to make that tradeoff of paying
[57:00] a few bucks for an o provider instead of
[57:03] going ahead and implementing your own o
[57:05] flow and dealing with all these things.
[57:07] Of course, let's say when you have
[57:09] thousands or millions of users and your
[57:11] authentication provider bill is
[57:13] crossing, let's say $10,000 or $20,000
[57:16] bill, then you can definitely consider
[57:19] migrating to your own authentication
[57:22] setup. By then, you'll have the revenue,
[57:25] you'll have your developer bandwidth and
[57:28] priority state. So, then you can
[57:30] definitely go ahead and implement your
[57:32] own o workflow, which definitely makes
[57:34] sense. But when you are starting out, it
[57:38] is always recommended to go with an O
[57:40] provider. But even if you do listen to
[57:42] this advice and you get an O provider,
[57:46] you still need to understand how
[57:47] authentication works. You need to know
[57:50] about configure, what can go wrong and
[57:52] how to integrate it securely. That is
[57:55] the reason we'll talk about
[57:57] authentication, different different
[57:58] issues in authentication right now.
[58:00] Starting with the first kind under
[58:02] authentication is the password storage.
[58:04] So since we are talking about
[58:06] authentication, let's start with
[58:08] passwords. Since most of you will deal
[58:11] with passwords even if you are using an
[58:13] oservice. So during the time of sign up,
[58:16] a user comes and they enter an email and
[58:19] a password. They hit enter and that goes
[58:22] to your server. Now the question is what
[58:25] do you do with it on the back end? Of
[58:28] course when we talking about server we
[58:29] mean the back end and you as a back end
[58:31] engineer. What exactly do you do with
[58:33] it? How do you store it so that you can
[58:35] verify it later when they log? And for
[58:38] some of the advanced users, this might
[58:40] sound very silly and a very beginner
[58:44] developer targeted, but we have to talk
[58:47] about this so that we can understand the
[58:50] reasoning behind the advanced password
[58:53] storage practices that we have today
[58:55] which are very common in the developer
[58:57] ecosystem. But as a beginner, you might
[58:59] not be aware of those. So the knive
[59:01] approach of storing password is of
[59:03] course having a database column with
[59:06] text type and you just store whatever
[59:08] the user has sent you in the plain text
[59:12] format right so let's say the user has
[59:14] something like 1 2 3 4 5 you take that
[59:18] this is your server and you store it in
[59:20] your database right so that the next
[59:22] time user wants to sign in he passes the
[59:25] email and 1 2 3 4 5 you which gets to
[59:28] your server the server fetch matches the
[59:31] user's password using the email from the
[59:33] database which is 1 2 3 4 5 m matches
[59:36] and the server lets the user login right
[59:38] as simple as it can get. But the problem
[59:41] with that is databases get breached
[59:44] every single day. If you follow the tech
[59:46] news or cyber security news, every other
[59:49] day you'll see a headline saying that
[59:52] this company's this database got
[59:53] breached and a lot of users credentials
[59:56] uh got leaked. And it happens to
[59:58] companies of all sizes, not just big
[60:01] companies and not just small companies.
[60:03] Every kind of company has the same kind
[60:06] of probability to go through a breach.
[60:08] And breaches happen for a lot of
[60:10] reasons. It it can be because of some
[60:13] insider employee trying to take revenge
[60:15] on you or it may be because you are
[60:17] using a third party service and they got
[60:19] breached and in turn your database got
[60:21] breached. There can be a lot of reasons
[60:23] but the truth is they do happen and when
[60:26] your database gets breached and you are
[60:28] storing your password in plain text
[60:30] format all those passwords are leaked.
[60:32] At that point you can argue that okay
[60:34] the moment you know you have a breach
[60:36] you go ahead and uh reset all the
[60:39] credentials of all the users log them
[60:40] out and ask them to create a new
[60:42] password. But the problem is the moment
[60:44] a user's password is breached their
[60:47] presence in any kind of internet website
[60:50] is also the reason being more than 70%
[60:54] of the users they use their same
[60:56] passwords in multiple sites right they
[60:58] use the same kind of email and password
[61:00] combination in pretty much all the
[61:02] sites. A very less number of users use
[61:05] password managers which randomizes the
[61:07] password for each site. But still a lot
[61:10] of internet traffic, a lot of internet
[61:12] users where you use the password. So the
[61:14] moment your database gets breached and
[61:16] you expose a certain user's email and
[61:19] password combination, the attacker can
[61:21] pick that up and they can run that on a
[61:24] lot of sites. can be payment related
[61:26] sites, it can be e-commerce sites, it
[61:28] can be social media sites, a lot of
[61:30] sites and there is a huge probability
[61:33] they will be able to match one of those
[61:35] sites and they will be able to take over
[61:37] that user's account. Usually users are
[61:40] not aware when database breaches happen
[61:43] unless they follow tech news very
[61:44] closely. So that is a huge security risk
[61:47] storing passwords in plain text in your
[61:50] databases. Even if there is no breach
[61:53] happening when you're storing passwords
[61:56] in plain text format that means that
[61:58] your developers the developers who are
[62:01] working on your system the developers
[62:03] who are building the back end they can
[62:04] see those passwords and your database
[62:07] administrators they can see those
[62:08] passwords anyone with the database
[62:11] access in your system they can see any
[62:14] user's password in your system so you're
[62:16] basically trusting every employee every
[62:19] contractor freelancer everyone who might
[62:21] access your systems with all your users
[62:24] credentials and their online presence.
[62:26] So by now we know that storing passwords
[62:29] plain text in our database is a wrong
[62:32] way to do it. So what is the solution?
[62:34] That's why people have come up with
[62:37] hashing. Now of course hashing was not
[62:39] necessarily invented for storing
[62:41] passwords in databases but hashing is a
[62:44] very good use case for password storage.
[62:47] Uh if you are from a computer science
[62:49] background, you will already be aware of
[62:52] this. Hash is typically a function which
[62:55] is called the hashing function which is
[62:58] one way that is the most important tool
[63:01] of any kind of hashing function. And the
[63:04] goal of this hashing function is it can
[63:07] take any kind of string 1 2 3 A B C at
[63:12] the rate any kind of strings as an input
[63:15] of any length also. The strings can be
[63:17] of any length starting from length of
[63:19] one to length of hundreds of characters.
[63:21] They can take any kind of input of any
[63:24] kind of length but in the output the
[63:27] condition is they always have to return
[63:30] a string or any kind of output of fixed
[63:34] length. Depending on what kind of hash
[63:36] that you use the length will differ but
[63:39] the condition is it always has to be
[63:41] fixed length. If the hashing function
[63:44] says that it will return the output of
[63:47] 27 characters, then the goal is it does
[63:50] not matter what is the length of our
[63:52] input. The output will always be of 27
[63:56] characters. And the second condition is
[63:58] for the same input does not matter how
[64:01] many times we call the hashing function.
[64:03] It always has to return the same output
[64:06] of the same length. Right? It cannot be
[64:08] a random function which gives us
[64:10] different output for the same input
[64:12] every time we call it. The output will
[64:15] always have to be same and the output
[64:17] will always have to be of fixed number
[64:19] of characters which summarizes what is a
[64:22] hashing function. And the last condition
[64:24] was it is always one way which means we
[64:27] can get the same output for the same
[64:29] input of the fixed number of characters.
[64:32] It does not matter how many times we run
[64:34] the hashing function but we should not
[64:36] be able to get the input from the output
[64:40] right it should be mathematically
[64:42] impossible to get the input from the
[64:44] output using the computing capability
[64:47] that we have at the moment given all
[64:49] these features of a hashing function
[64:52] this is a very good candidate for us to
[64:54] store our password in a database so what
[64:57] we do let's say the password is 1 2 3 4
[64:59] 5 instead of storing this particular a
[65:02] string in our database. We take the hash
[65:05] of it. Let's write now let's say h
[65:08] password hasher the input is 1 2 3 4 5
[65:12] there is a cost factor which we'll
[65:14] ignore and we say generate hash gives us
[65:17] a set of characters let's say paste it
[65:20] here. Okay. So instead of storing 1 2 3
[65:23] 5 we pass it to a hashing function. In
[65:26] this case we pass it through bcrypt
[65:28] which is a very popular hashing library.
[65:30] and we store this hash in our database.
[65:33] So the next time the user logs into our
[65:36] database, what happens? We fetch the
[65:39] hash of the password for that user which
[65:42] we have stored in the users table or the
[65:44] accounts table or wherever. We fetch the
[65:46] stored password, the hashed password of
[65:48] the user. Then what we do, we take the
[65:52] user's input for the sign-in attempt. We
[65:55] take that password and we hash it and we
[65:58] try to match whether the current hashed
[66:01] password matches our store hashed. If it
[66:03] does then the user has typed the right
[66:06] password and we let them we let the sign
[66:09] in successfully. Now in this case think
[66:11] about the situation of our database
[66:14] getting breached. What happens? The
[66:15] attacker gets access to all the password
[66:19] hashes of all our users. the hashes of
[66:21] the passwords, not the actual password.
[66:23] And since one of the properties of the
[66:26] hashing function is you cannot under no
[66:29] circumstance with the computing power of
[66:32] our current systems get the input from
[66:36] the output of a hash. The user's
[66:38] identity is safe in the internet. The
[66:41] password is never exposed. The attacker
[66:44] under no circumstance can get the access
[66:46] to the actual password. Now that we have
[66:48] discovered hashing, the use of hashing
[66:50] to store our password securely in our
[66:53] database, we should be secure safe,
[66:55] right? Unfortunately, that is not the
[66:58] case. Since hashing has become the
[67:00] industry standard for storing passwords
[67:03] in databases, of course, attackers also
[67:07] know this fact. And what they have done
[67:09] is they have built a huge storage of
[67:13] preomputed hashes. Let's say there is a
[67:16] big table which can be used in scripts
[67:20] like Python or any other exploiting
[67:22] scripts. And this table is basically a
[67:26] one to1 map. For example, for the string
[67:29] something like 1 2 3 4 5 which is a
[67:31] common password that people use in a lot
[67:33] of sites. For that they will have a hash
[67:37] something like dollar like mapped to
[67:39] this. Same way for the string password
[67:42] they'll have some other hash. If you do
[67:45] a simple Google search, you can find an
[67:47] image like this. So where you can see
[67:50] there are common passwords on the left
[67:52] side and hashes of those on the right.
[67:54] So train table is basically a table with
[67:57] common passwords and their hashes. And
[67:59] of course not every hash returns the
[68:02] same string the same output string for a
[68:05] particular input. But since usually
[68:08] there are industry standards of which
[68:11] hash is currently the most popular. So
[68:14] attackers can use that particular hash
[68:17] to build this particular rainbow table
[68:19] of common passwords and their hashes.
[68:21] Now using this what they can do is let's
[68:24] say your database gets breached but this
[68:27] time instead of storing your passwords
[68:30] in plain text you have stored them using
[68:32] hashes and you are all confident that
[68:35] you are super safe the attackers can
[68:37] never get access to your users
[68:39] credentials but again what happens once
[68:43] the database is breached and attackers
[68:45] get access to all those hashed passwords
[68:49] one of the techniques that they can
[68:51] apply is taking a rainbow table like
[68:53] this which has the mapping of all the
[68:55] common passwords and their hashes. they
[68:58] can run a lookup and when they do that
[69:01] there is a huge probability that some
[69:03] percentage of your users are using
[69:07] commonly used passwords like password or
[69:09] 1 2 3 4 5 or password at 1 2 3 all these
[69:12] common passwords and those attackers
[69:15] they can get a couple of matches where
[69:18] the hash is exactly the same as one of
[69:21] the hashes in the rainbow table and
[69:23] since a hash function will always return
[69:26] the same output put string with the same
[69:28] number of characters for a particular
[69:30] input. They can exactly reverse map what
[69:34] is the password of the user for that
[69:36] particular hash and using that they can
[69:38] find out the passwords of at least some
[69:41] percentage of your users and that is why
[69:44] you're still not safe even if you just
[69:46] use hashing to store your passwords in
[69:49] your database. So what we can do for
[69:51] this situation is something called
[69:54] salting. Now what is salting? So far we
[69:57] have discussed that for each input of a
[70:00] commonly used password something like 1
[70:02] 2 3 4 5 will always produce the same
[70:06] hash like z 7 something of some number
[70:10] of characters as long as you are using
[70:12] the same hashing function and since they
[70:15] always produce the same hash for the
[70:18] same input they are prone to rainbow
[70:20] table attacks in order to prevent that
[70:22] sameness what we have come up with is
[70:25] salting. Now what does salting mean? It
[70:27] is a very simple trick/ technique to
[70:31] avoid this sameness problem of same
[70:34] input generating the same output which
[70:37] is universally. Now what we do a user
[70:40] signs up say with the name a at the
[70:43] ratemail.com
[70:46] and the password 1 2 3 4 5. In the first
[70:50] method what we used to do we used to
[70:51] store in plain text. Second, we started
[70:55] using a hashing algorithm. By the way,
[70:57] for a long time, BCrypt has been the
[71:00] default hashing algorithm for pretty
[71:03] much all the web apps on the internet.
[71:05] But recently, Argon 2 ID has been the
[71:09] industry standard for the most secure
[71:11] and most performant hashing algorithm.
[71:14] That is something that you should know
[71:15] of and you can do more reading on that
[71:18] on your own. One of the good resources
[71:21] for reading about authentication is is
[71:24] Lucia O. Lucia has been one of the good
[71:28] authentication libraries with good
[71:30] primitives and a very well-ritten
[71:32] documentation but Lucia is no longer a
[71:36] authentication library. Instead it is
[71:39] more of a guidance towards implementing
[71:42] your own authentication using the best
[71:45] industry practices etc. So it is a very
[71:48] good resource to understand the
[71:50] mechanics of secure authentication and
[71:52] industry standards is something that you
[71:55] can explore on your own to implement
[71:57] secure authentication. Now coming back
[72:00] that is the second method where we
[72:02] implemented hashing. Now in the third
[72:03] method what we are saying is just
[72:06] hashing is not enough. We also have to
[72:09] integrate salulting here. Now what does
[72:11] salulting mean? Let's say the user then
[72:13] signs up with these credentials which is
[72:16] a zmail.com and 1 2 3 4 5 as password.
[72:19] Previously, previously what we used to
[72:21] do, we used to take the password 1 2 3 4
[72:23] 5 and run it through a hashing function
[72:26] in case of argon 2 ID and that or brypt
[72:29] and that returned us some kind of hash
[72:32] of some number of characters. Now in
[72:34] order to prevent the sameness problem
[72:36] what we'll do we will add a new element
[72:38] to this which is a random number. So
[72:41] instead of just passing the password
[72:44] string, we'll also add a salt and salt
[72:47] in this case is just a string which is
[72:50] randomly generated for that particular
[72:53] user. Let's say this is the user 14 in
[72:56] our platform. So for user 14, we have a
[73:00] database row in our database where we
[73:03] store the user's name, we store the
[73:05] user's email, we store the hashed
[73:06] password. Now we will also store the
[73:08] user's salt. We'll generate a salt. Now
[73:11] this salt has to be generated from a
[73:14] cryptographically sudo random generated
[73:16] function. You'll easily find all these
[73:18] different kinds of functions from very
[73:20] popular libraries. OpenSSL is one of
[73:22] those. And we have to generate this salt
[73:25] which will be something like SP3
[73:28] some string and we'll also store that in
[73:30] our database. And while hashing what we
[73:33] do we take the password we concatenate
[73:35] with the salt is a randomly generated
[73:38] string that is unique to this particular
[73:40] user in our platform and then we hash
[73:42] the whole thing and after that whatever
[73:45] we get we store that in our hashed
[73:47] password column. Now in this new
[73:50] scenario what happens? Let's say our
[73:52] database gets breached. The attacker
[73:54] gets access to all the hashed passwords
[73:58] and the salt and users email everything.
[74:02] But in order to get access to the user's
[74:04] actual password, not the hashed
[74:06] password. Previously they used rainbow
[74:08] tables which had a mapping of users
[74:11] common passwords and the hashed version
[74:13] of it. Now when they run the rainbow
[74:16] table against this leaked database, they
[74:20] will find zero results because each of
[74:22] these hashed passwords have been hashed
[74:25] with a randomly generated salt. So this
[74:28] hashed string will never match any other
[74:31] string in the world. It does not matter
[74:34] even though the common password is 1 2 3
[74:36] 4 5 and the user's password is 1 2 3 4 5
[74:40] but the attacker will never get to know
[74:42] this because this 1 2 3 4 5 which is the
[74:45] common password and the hashed version
[74:47] of that which is in the rainbow table of
[74:50] the attacker and this version which is
[74:52] the 1 2 3 4 5 is the actual password of
[74:55] the user in our platform but the hashed
[74:58] version of that has been hashed using a
[75:00] salt which we have generated randomly.
[75:02] So there is no way these two are ever
[75:04] going to match and that is how we
[75:07] prevent rainbow table attacks by using
[75:10] salts and not just a hashing function
[75:13] for storing our password. Now with the
[75:15] introduction of hashing with the
[75:17] introduction of salting we should be
[75:19] completely safe from any kind of
[75:21] password based attacks. Unfortunately
[75:23] that is still not true. Now comes
[75:26] another threat which is the brute force
[75:29] attacks. These days especially with the
[75:32] advent of all these LLMs and all GPUs
[75:35] have become very popular and there are
[75:39] companies there are manufacturers there
[75:40] are providers also cloud providers which
[75:43] provide GPU instances for some fixed
[75:47] amount of price. Now modern graphic
[75:50] cards or GPUs they are very good at
[75:53] computing hashes. A single GPU can
[75:56] compute billions of SSHA 256 hashes per
[76:00] second. Billions. So even with salting
[76:03] an attacker with your database can do
[76:06] what's called an offline brute forcing
[76:08] for each user. They can take the salt
[76:10] and they can try common passwords one by
[76:13] one. They can hash that common password
[76:16] combined with the salt and they can
[76:18] check the hashed password with the
[76:21] breach hash password. And with their
[76:23] capability of billions of attempts per
[76:27] second, they can even try every password
[76:30] up to eight characters, every common
[76:32] password pattern, every word with common
[76:35] substitutions within a matter of days.
[76:38] And in order [clears throat] to prevent
[76:39] this problem, we do not use common hash
[76:42] functions like SHA 256 or MD5. These are
[76:47] also hash functions commonly used for
[76:50] file-based hashing to match the
[76:52] integrity of files when we are
[76:54] transferring files over the internet.
[76:56] But we do not use them for password
[76:59] hashing exactly for this reason because
[77:02] our graphics card computing is so fast
[77:05] at these hashes that they can do
[77:08] billions of hashing functions attempts
[77:11] per second. This is the exact reason we
[77:13] use slow hashing functions which I have
[77:16] already mentioned. It's called decrypt
[77:18] or script or the current industry
[77:22] standard which is argu ID. These are
[77:25] called slow hashing functions and they
[77:28] have been specifically made for password
[77:30] hashing. The other hashing functions the
[77:33] MD5 SHA 256 these are general purpose
[77:35] hashing functions which have a lot of
[77:37] use cases but these ones the slow
[77:39] hashing functions which are deliberately
[77:41] made slower because of the use case of
[77:44] password hashing they have what we call
[77:46] as a cost factor cost factor or also
[77:49] called as work factor which controls how
[77:53] slow we want them to be depending on our
[77:56] systems bandwidth depending on our
[77:58] systems computing capability we can
[78:01] decide how slow we want these algorithms
[78:04] to be. So we can decide while we are
[78:07] hashing our passwords for a new user, we
[78:10] can decide whether we want this
[78:12] particular hashing to take 100 millconds
[78:15] or we want it to take 5 millconds that
[78:17] is on us depending on how much latency
[78:20] how much computing power we can afford
[78:23] in our system. Now if you think about it
[78:25] for a genuine user who is trying to log
[78:28] into our platform with their email which
[78:30] was a at the ratemail.com and 1 2 3 4 5
[78:35] and we are using argon do id or bcrypt
[78:39] for hashing this and we have decided
[78:41] that we want this particular hashing
[78:44] function to take let's say 400 millconds
[78:46] right so for a genuine user logging in
[78:49] through browser the login taking
[78:52] somewhere around 400 to 600 milliseconds
[78:54] is not a big deal. In fact, this is
[78:57] almost imperceptible to the user. But
[79:00] for the same scenario for an attacker
[79:02] for a malicious user who is trying to
[79:05] brute force his way into our system by
[79:08] taking a breached database and trying
[79:10] out billions of guesses offline. For
[79:13] them, this changes the whole equation
[79:16] because previously when they could try a
[79:19] billion attempts per second, now it
[79:22] comes down to just four or five attempts
[79:25] per second. Which means instead of
[79:27] cracking being able to crack users
[79:30] passwords in the matter of days, now it
[79:33] will take them decades or even
[79:35] centuries. The next topic to discuss
[79:38] under authentication is sessions. Your
[79:40] user has logged in and they have
[79:44] provided their email address. They have
[79:46] sent it to your server. You have checked
[79:49] with hashing and whatever authentication
[79:51] mechanism that you have and you have
[79:53] made sure that your user has proven
[79:56] their identity. Now what is the next
[79:58] step? We cannot possibly make our users
[80:03] enter their password every time they
[80:05] want to access our platform or every
[80:07] time they want to make a new request.
[80:09] that would be a very bad user
[80:12] experience. So for that we need to
[80:15] remember that they have already
[80:17] authenticated with our system with our
[80:19] platform and this is exactly where we
[80:22] talk about what we call as sessions.
[80:25] When a user successfully signs in or
[80:28] successfully logs in the server does
[80:31] three things. First, it generates a
[80:34] random session identifier. I 1 2 3 A Z
[80:39] whatever. This is a very long random
[80:42] string. Ideally somewhere between 128 to
[80:46] 256 characters and again it must be
[80:50] generated by a cryptographically secure
[80:53] pseudo random number generator function
[80:55] which are provided by popular libraries.
[80:57] Why do we need to make this random?
[80:59] Because if an attacker can guess your
[81:02] session ID, if they can guess this
[81:04] particular session identifier, they can
[81:07] potentially hijack any session of any of
[81:10] your users. And by making sure that our
[81:13] session identifier, this whole session
[81:15] ID is somewhere between 128 characters
[81:17] to 256. Even if it is just 128
[81:21] characters or 128 bits, we are making
[81:24] sure that there are more possible
[81:27] session ids than the number of atoms in
[81:30] our universe. Which means that guessing
[81:32] this number is almost practically
[81:34] impossible. The second thing that our
[81:36] server does is storing this session
[81:40] identifier in our database. Now this
[81:43] could be radius which provides a very
[81:46] fast setting and accessing time which
[81:49] can provide a better user experience or
[81:52] it can be your primary database also
[81:54] something like posgress or MySQL. With
[81:57] this session identifier we also store
[82:00] some kind of metadata in our database
[82:03] again in radius or our own database.
[82:06] things like who does this session
[82:08] belongs to the users information when it
[82:11] was created so that we can do operations
[82:14] like timing it out revoking etc when it
[82:17] will expire or default expiry time 7
[82:20] days or whatever the IP address of the
[82:22] user so that in the user's dashboard we
[82:25] can show from which location this
[82:27] sign-in attempt was made or which are
[82:30] all the locations where the user has
[82:33] signed in and also the user agent the
[82:36] user agent which is basically a request
[82:39] header in our API calls. This tells our
[82:42] server from what kind of device or what
[82:44] kind of browser we are trying to access
[82:47] the platform. So using the user agent
[82:49] our back end our platform can atom can
[82:53] know that the user is trying to access
[82:55] from a Chrome browser or a Firefox
[82:57] browser from an Android phone from an
[82:59] iPhone whatever the device type or the
[83:01] browser type is. And the third thing,
[83:04] the last thing, the server sends this
[83:07] session identifier, this
[83:08] cryptographically safe session
[83:10] identifier to the browser and asks the
[83:14] browser to store it inside a cookie. Now
[83:17] since this is stored inside a cookie,
[83:20] all the subsequent request that is made
[83:23] to our platform or our back end, this
[83:26] particular session identifier is always
[83:28] sent back to us to our platform. And for
[83:32] each of those requests, the server
[83:34] extracts the session ID, the 128
[83:37] character random number or random string
[83:40] from the cookie. It looks up in the
[83:42] persistent store whether it is radius or
[83:45] posgress depending on your
[83:46] implementation. Finds the associated
[83:49] user who has initiated this session who
[83:52] is the user of this session and finally
[83:54] it knows that this is the particular
[83:56] user who is currently making the
[83:58] request. Now even if you are using JWDs
[84:02] which have a slightly different format a
[84:05] slightly different workflow because they
[84:07] are stateless and we don't maintain the
[84:10] session in our persistent store but the
[84:13] philosophy of identifying an
[84:15] authenticated user works pretty much the
[84:18] same way as a stateful workflow which we
[84:21] just discussed. Now when you are using
[84:24] cookies there are some flags there are
[84:27] some configuration of a cookie that we
[84:29] should be aware of and that is always
[84:32] recommended to be used in a production
[84:34] system. The first one being HTTP
[84:38] only. This means that when we set HTTP
[84:41] only flag to true for this cookie which
[84:43] has our session identifier. This means
[84:46] that if your site has an XSS
[84:49] vulnerability, we'll talk about XSS in a
[84:52] bit, but it basically means that if an
[84:55] attacker is able to run JavaScript in
[84:59] your user's browser through your
[85:00] platform through some vulnerability in
[85:03] your site, then your site or your
[85:06] platform is said to have an XSS
[85:08] vulnerability. If [clears throat] you do
[85:09] have that, then some potential
[85:11] JavaScript can read your local storage.
[85:15] So storing your session identifier or
[85:17] storing your JWT tokens in your local
[85:20] storage is always discouraged. That is
[85:22] why setting HTTP only to a cookie. Make
[85:25] sure that this malicious JavaScript
[85:28] snippet it does not have access to this
[85:31] particular cookie. Of course, JavaScript
[85:33] can also read cookies only if HTTP only
[85:37] is not set to true. And that is why it
[85:39] is important if you're storing any kind
[85:41] of sensitive information related to
[85:43] authentication. This is usually a
[85:45] session identifier in case of stateful
[85:48] authentication or AJ token in case of
[85:50] stateless authentication. It is
[85:52] important that you make this flag only
[85:55] to true so that JavaScript cannot access
[85:58] your session ID or your JWT token. The
[86:01] second flag is secure. Then this flag is
[86:04] set to true. Your browser makes sure
[86:06] that this cookie is only transferred
[86:09] back to your [clears throat] platform,
[86:10] back to your back end only if the
[86:12] connection is HTTPS.
[86:15] It will not try to send the cookie over
[86:17] HTTP or HTTP protocol. if TLS or SSL is
[86:22] not enabled for that connection. Now it
[86:24] is important because HTTP traffic can be
[86:28] intercepted on public networks on public
[86:30] Wi-Fi or cafes by malicious ISPs or if
[86:35] the Wi-Fi router itself has some kind of
[86:38] spyware configured which can read all
[86:40] the traffic flowing through that
[86:43] endpoint flowing through that hop. So if
[86:46] your sensitive cookie which has the
[86:48] session identifier or the JWT token, it
[86:51] gets sent over an HTTP connection can be
[86:54] stolen by anyone who has access to that
[86:57] endpoint who has set up that spyware or
[87:00] someone who is observing the traffic
[87:02] with a tool like Wireshark. So the
[87:05] secure flag make sure that your cookie
[87:08] is only transferred over HTTPS
[87:11] connections which are by default
[87:12] encrypted. Even if someone is watching
[87:15] your traffic, they cannot make sense of
[87:17] it because everything is encrypted.
[87:19] Third important flag is same site. This
[87:22] flag controls whether this particular
[87:25] key can be sent during cross origin
[87:28] requests. Now we'll talk about what is
[87:30] cross origin. But this can have three
[87:33] kind of values. One is strict, second is
[87:37] lax and third is none. Okay. What does
[87:40] strict mean? It is exactly what it
[87:42] sounds like. The cookie where we have
[87:45] stored our session identifier or our JWT
[87:48] token. It will only get sent to the
[87:50] domain or the platform or the site where
[87:53] the request is originating from which is
[87:56] essentially our own back end. So for
[87:58] example, if someone clicks on a link
[88:01] which is a link to your site but it is
[88:05] hosted on some other site. In that case
[88:07] the cookie will not be sent because this
[88:10] is essentially not your originating
[88:12] request. It will only get sent if it is
[88:15] a request is starting from your own
[88:17] front end from your own site. with the
[88:20] same site flag set to lax. What happens?
[88:23] The cookie will be sent for top level
[88:26] requests which means a direct link for
[88:29] your site but it will not get triggered
[88:31] for other types of elements like images
[88:34] or iframes. We'll cover why we are
[88:38] talking about images or iframes when we
[88:40] are talking about links and duplicates
[88:42] in a attack class which is called CSR
[88:45] which is called cross-sight request
[88:47] forgery which involves making use of
[88:50] images and iframes to trick our server
[88:53] into believing that the request is a
[88:56] genuine request originating from our
[88:58] platform or our site or our front end.
[89:01] So with the same site configured to
[89:03] lags, we are only allowing top level
[89:06] links and not any kind of triggers
[89:08] started from images or iframes. When it
[89:11] is set to none, it is the most relaxed.
[89:13] It is sent for all kinds of request. But
[89:16] it requires that the secure flag has to
[89:20] be at least set to for some kind of
[89:22] security. So in our case for storing a
[89:25] session ID cookie you either want strict
[89:29] that is the best case scenario or you
[89:31] never want to make it as none. This
[89:33] prevents this whole class of attack
[89:35] which is called CSRF or site request
[89:38] forgery which we'll cover in a later
[89:40] part of this video. Now with that
[89:43] talking about cookies we have covered
[89:45] talking about stateful authentication
[89:48] and the kind of vulnerabilities and the
[89:51] security mechanisms that you have to
[89:53] keep in mind when you are dealing with
[89:54] stateful authentications.
[89:55] [clears throat] Now coming to stateless
[89:58] authentication where we are primarily
[90:00] dealing with JWT. There is an
[90:02] alternative to stateful authentication
[90:05] or stateful sessions or serverside
[90:07] sessions which are called JWTs. Now the
[90:10] difference is with sessions what happens
[90:13] your server your database it stores the
[90:17] session data the users information the
[90:20] IP address the user agent whatever
[90:23] information that particular session has
[90:25] it stores it in the database and it
[90:28] gives the client just the ID of the
[90:31] session. This is just one column of that
[90:34] session row and the client stores that
[90:37] ID and in every subsequent request our
[90:40] server our database is able to take out
[90:44] that particular session row by using
[90:46] this ID is the session ID. The
[90:48] difference in JWT is the whole session
[90:51] data. This as you can see the decoded
[90:54] payload that is shown here in the
[90:56] official JWT site. This is called
[90:57] JWT.io. Here the actual session data is
[91:01] sent to the user or sent to the front
[91:04] end sent to the browser. So that for
[91:06] every subsequent request the user the
[91:09] client is going to tell us who the user
[91:12] is. One natural question that comes to
[91:15] mind in this case is if the user is
[91:18] going to tell us if the front end or
[91:20] browser is going to tell us who the user
[91:22] is, isn't it prone to all kinds of
[91:25] attacks like the access is within the
[91:28] user's hand? Now if they want they can
[91:31] imperson it as any other user in the
[91:33] platform and tell us that I am not user
[91:36] A and I am user B. So I should have
[91:39] access to user V's account and a lot of
[91:42] different kinds of attacks like that.
[91:43] Fortunately that does not happen because
[91:46] of how JWTs itself are constructed and
[91:50] all the different pieces that come
[91:52] together to make a JWT based
[91:55] authentication workflow possible. Now if
[91:57] we take a look at this particular JWT
[92:00] example which is shown here, it has
[92:02] three parts. The header which is the
[92:05] first part which is shown in green. The
[92:08] payload the middle part or the second
[92:10] part which is shown in white and the
[92:13] last part which is also called the
[92:14] signature is shown in purple here. Now
[92:17] the header it describes the token. It
[92:21] describes what kind of algorithm was
[92:24] used for this particular JWT. The
[92:27] payload contains what we call as claims
[92:31] in the JWT jargon. It is basically some
[92:34] pieces of information that we manually
[92:36] store inside the JWT for all the back
[92:39] and forth transferring that happens
[92:40] between the client and the server. Now
[92:42] if you take a look inside the claims
[92:45] table, we have a couple of common
[92:47] fields. One is the sub field as per the
[92:51] JWT standard. This is the subject of the
[92:54] JWT and in other words the actual user
[92:57] which can be the ID of the user as per
[93:00] the platform as per our platform. It can
[93:03] be UU ID or any kind of ID that you
[93:05] generate for your platform for your
[93:08] database. It also includes another field
[93:11] called IAT which is the actual timestamp
[93:14] when the JWT was created. And using this
[93:18] particular field, our server logic, our
[93:21] server code can decide whether it is
[93:23] timed this JWT is expired or not
[93:26] depending on when it was issued and for
[93:28] how long we are letting JWTs to work.
[93:31] Apart from these ones, the default ones,
[93:35] you can also add your own claims. Claims
[93:38] are just a fancy way of saying key value
[93:41] pairs, pieces of information that you
[93:43] can store inside AJW. So apart from the
[93:46] default ones, you can also store your
[93:48] own custom claims. In this case, the
[93:51] name of the user is stored and also the
[93:54] information that whether this particular
[93:56] user is an admin or not that is also
[93:58] stored as a custom claim. Now the last
[94:01] part which is in the purple here inside
[94:04] the JWT token. The last part we call as
[94:08] JWT signature which involves three
[94:10] parts. One is the header. Second, the
[94:13] payload and taking these two and signing
[94:16] them with a secret token. Again,
[94:18] [clears throat] a randomly generated
[94:20] cryptographically secure string and we
[94:23] sign these two header and payload
[94:26] together. And whatever we get that is
[94:28] the signature of this the last part.
[94:30] This is how it typically works in case
[94:32] of JWT based workflow which is the
[94:35] stateless workflow. user comes and
[94:38] provides their email and their password,
[94:41] sends it to our server. Our server
[94:43] verifies it and if the password is
[94:46] successful and everything. Now in this
[94:48] flow also we use the same kind of
[94:50] password storage and password
[94:52] interaction mechanism which is hashing
[94:54] the password salting the password and
[94:55] everything that does not change. What
[94:57] changes is the actual session storing
[94:59] and session not storing part. So here
[95:02] after the password matching and
[95:03] everything is successful the server
[95:05] creates a JWT which looks something like
[95:08] this with the user's ID and other
[95:10] relevant information like if if they
[95:13] want to store the user's name the admin
[95:15] and the issued at field is automatically
[95:17] created by whatever library that we are
[95:19] using for interacting with JWTs then the
[95:22] server signs the payload using a string
[95:26] a random string which is stored inside
[95:28] the environment variable of the server
[95:31] using that string it signs the payload
[95:33] and whatever JWT is generated after the
[95:37] signing this JWT is sent to the client
[95:40] for storing and for sending this back to
[95:43] the server for every subsequent request.
[95:46] Now client take this stores it ideally
[95:49] in memory or in local storage in some
[95:52] cases or in cookies and for every other
[95:56] subsequent request the client sends this
[95:59] back in an authorization header. Now
[96:01] server gets the request. It tries to
[96:04] extract this particular JWT from the
[96:07] authorization header. It verifies the
[96:09] signature. Usually libraries provide a
[96:12] function called verify which takes
[96:15] secret key which is stored again inside
[96:17] our environment variable and it tells us
[96:20] whether this JWT is successfully
[96:23] verified or not. If the signature is
[96:25] valid then the verify function will
[96:27] return true and the server will know
[96:29] that this payload has not been modified
[96:32] or has not been subjected to any kind of
[96:35] tampering. So the whatever information
[96:38] inside this is completely true. Now
[96:41] looking at this whole flow, one big
[96:43] advantage is the server does not need to
[96:46] store anything inside the database as
[96:48] compared to the previous stateful
[96:50] workflow where we had to store the
[96:52] session information either in radius or
[96:54] our database. In this case, everything
[96:57] happens on the fly during runtime by
[96:59] checking just the JWT claims. And
[97:02] because of this region using JWTs
[97:05] scaling is a lot easier because there is
[97:07] no overhead of interacting with our
[97:09] database or caching layer using radius.
[97:12] But even with JWTs there are of course
[97:14] some of the less favorable properties of
[97:17] JWTs that we have to talk about since we
[97:19] are talking about security. The first
[97:21] one which is the very obvious and very
[97:23] important one is revocation is hard.
[97:26] Now, if you think back, if you look back
[97:29] at our sessions example, with sessions,
[97:32] if you wanted to log a user out, what
[97:35] you had to do was simply go into your
[97:38] database and delete that particular
[97:41] session from the database immediate and
[97:43] the next time the user refreshes or
[97:46] sends any kind of request, the front-end
[97:48] platform should ideally log the user
[97:50] out. But if we talk about JWTs, this
[97:54] functionality, this revoking
[97:55] functionality, at least the immediate
[97:58] revoking functionality does not work as
[98:01] smoothly. You cannot just delete a token
[98:04] from the client. Since JWTs are created
[98:07] and sent to the client for storing it
[98:10] and sending it back to us for every
[98:12] subsequent request, we cannot just ask
[98:15] the client to delete the token from the
[98:17] browser. And in turn as a result of this
[98:20] one primary security vulnerability that
[98:22] arises here is if the user's account is
[98:26] compromised if somehow some other
[98:28] malicious user got access to the user's
[98:31] account and the user sends us as a
[98:34] platform a support query that their
[98:37] account has been compromised and they
[98:39] want us to revoke all their logged in
[98:42] sessions [snorts] from all devices. Now
[98:44] we are in a difficult spot since we have
[98:47] implemented stateless authentication. We
[98:49] cannot help the user in any way because
[98:52] we don't have the capability to revoke
[98:54] any kind of sessions from any devices.
[98:57] We had implemented stateful
[98:58] authentication then we could help the
[99:00] user by logging out of all the devices
[99:03] in a moment's notice. Of course over the
[99:06] time after realizing the limitations of
[99:09] JWTs the community has come up with some
[99:12] workarounds. One of the popular ones is
[99:15] blacklisted tokens which means that for
[99:17] that particular user we take that
[99:19] particular user the next time the
[99:21] request comes and we add it as a
[99:23] blacklist to our uh database or to our
[99:27] caching layer with radius and we call
[99:29] that a blacklisted token which means we
[99:32] will not serve successful responses for
[99:36] any requests that has this particular
[99:39] token attached to it. The second one,
[99:41] the second workaround is using short
[99:44] expiration expiration time with refresh
[99:48] tokens. Now this is a very popular
[99:50] workflow. What happens with this is
[99:52] instead of issuing just one token to the
[99:55] user after a successful login what we do
[99:58] after a successful login we issue two
[100:01] kinds of token. One is access token and
[100:04] the second one is a refresh token. Now
[100:07] the general practice is keeping the
[100:09] expiry of access token to something very
[100:13] short 5 minutes or 10 minutes and the
[100:16] expiry of refresh token to something
[100:19] longer let's say 1 day or 7 days
[100:21] depending on how paranoid you are how
[100:24] secure you want your systems to be and
[100:26] for every subsequent request the user
[100:29] will attach the access token but once
[100:32] the 5 minute window is gone once the
[100:35] access token is expired hired.
[100:37] Technically what happens the server will
[100:39] obviously throw 401 unauthorized
[100:42] response code back to the client and in
[100:44] the client when it sees that our server
[100:47] has responded with 401. What it will do?
[100:50] It will use the refresh token and the
[100:53] refresh token is supposed to be saved by
[100:56] the client upon successful login
[100:59] completion which it will receive from
[101:00] the server. The client will save this
[101:02] refresh token somewhere safe in local
[101:04] storage. And when the access token is
[101:06] expired, the client will send the
[101:08] refresh token back to the server saying
[101:11] that uh the access token is expired. I
[101:14] need a new access token. The server will
[101:16] check the validity of this refresh token
[101:18] and it will check whether the refresh
[101:20] token is expired or not. If it is not,
[101:22] then it will again issue two sets of
[101:24] token again a new access token and a new
[101:27] refresh token and the cycle continues.
[101:29] After that what happens with this flow
[101:32] is even if the account gets compromised
[101:35] in some way and the attacker is able to
[101:38] get a hold of the access token then the
[101:41] session will only last for 5 minutes
[101:43] after that they cannot refresh the token
[101:45] since they do not have access to the
[101:47] refresh token. Even if they do have
[101:49] access to the refresh token again that
[101:51] will also expire in one day. So these
[101:54] are not perfect workarounds but these
[101:56] are the workarounds that the community
[101:58] and the engineering standards have come
[102:01] up with to mitigate the revocation
[102:04] challenge of JWTs. And another confusion
[102:08] that usually happens is this particular
[102:11] string which is the payload part of the
[102:14] JWT. This is just a B 64 encoded string.
[102:18] So if we take this and let's paste 64 we
[102:22] paste here and we say decode then we can
[102:25] see the full JSON here ID of the user
[102:28] the name whether the user is admin or
[102:30] not when was this issued etc. Of course
[102:33] we cannot really go ahead and make any
[102:36] change here. Let's try to do that. Let's
[102:38] say instead of John do we remove the E
[102:40] part. So now it's just John do and we
[102:43] take this and we let's say we want to
[102:46] encode this. We paste this new JSON and
[102:49] we encode it in the new B 64 and let's
[102:52] paste let's copy this new B 64 string.
[102:56] Go back to RGWT and let's try to change
[102:59] it here. Now the moment you try to
[103:01] change the payload in the signature part
[103:04] which is in turn the verification part
[103:06] it says that the signature verification
[103:08] has failed which means that the server
[103:10] will immediately know someone has
[103:13] tampered with the payload and this JWT
[103:16] should not be trusted and the server
[103:18] will not allow the request to go
[103:20] through. But the fact that this string
[103:23] is just a base 64 encoded string means
[103:26] means that we should not store any kind
[103:29] of sensitive information inside this
[103:31] only store those kinds of information
[103:34] which when exposed to external users or
[103:37] malicious users. There is nothing much
[103:39] they can do with that information. It is
[103:42] only helpful to our server. And the last
[103:45] problem and the most discussed problem
[103:48] with are the storage. Where should you
[103:52] keep the JWT token when you send it back
[103:55] to the client? Where is the ideal spot
[103:58] for the client to keep the JWT token?
[104:01] Now, local storage is still the most
[104:05] used solution even though local storage
[104:07] is vulnerable to a lot of different
[104:10] kinds of attacks since it is accessible
[104:12] by any JavaScript snippet if your site
[104:15] is vulnerable to XSS based attacks. So,
[104:18] local storage is obviously not a good
[104:22] choice since XSS can steal it. The
[104:24] second option is cookies and for cookies
[104:27] again in order to prevent JavaScript
[104:30] from accessing that cookie you have to
[104:32] make it a HTTP only cookie which we just
[104:35] discussed. Now with all this you are
[104:37] anyway back to our cookie based solution
[104:40] the HTTP only cookie based session
[104:42] solution. So my general advice when it
[104:46] comes to authentication, when you're
[104:47] choosing between stateless and stateful
[104:49] authentication is unless you have
[104:52] specific scaling requirements like
[104:54] horizontal scaling, multiple servers
[104:56] being able to authenticate a particular
[104:58] user request, unless you are in a
[105:01] situation like that, always prefer
[105:03] stateful authentication, always prefer
[105:05] sessions. And even if you have scaling
[105:08] requirements, even if you have a
[105:10] requirement where multiple servers need
[105:12] to authenticate a particular user
[105:15] request, you can make use of distributed
[105:17] key value pair based databases like
[105:19] radius to store the user sessions. That
[105:22] is not a problem. So session based
[105:25] authentication, stateful authentication
[105:26] is always preferred and always advised
[105:29] as per my opinion over stateless
[105:31] authentication. The tradeoffs of
[105:34] stateless authentication are just not
[105:37] worth it. Stateful authentication or
[105:39] session based authentications are even
[105:41] simpler. The revocation strategies very
[105:45] straightforward and the whole workflow
[105:48] and the architecture is compatible with
[105:51] most kind of SAS projects. But if you do
[105:56] use JWTs, always use short expiration
[106:00] times. something from minutes to hours,
[106:03] not days. And implement refresh token
[106:06] flows with serverside storage and always
[106:09] use HTTP only cookies rather than local
[106:12] storage. With all these different
[106:14] workarounds, you can make the pain
[106:17] points of stateless authentication go
[106:20] away, but they still feel like hacks as
[106:23] compared to a stateful authentication.
[106:25] One more important piece of topic when
[106:28] we are talking about authentication is
[106:29] rate limiting. A very important
[106:32] mechanism for securing your
[106:34] authentication. Without rate limiting,
[106:36] if you have set up your server, what
[106:38] happens? An attacker, a malicious user,
[106:41] they can try thousands of requests per
[106:45] second, per minute, millions of billions
[106:47] of requests for trying different
[106:49] different kinds of password, different
[106:50] different combinations of username and
[106:53] passwords on your server on your
[106:55] authentication endpoint. And since you
[106:57] are not limiting the rate at which a
[107:00] particular user can make API calls or
[107:03] send you requests, all of these go
[107:05] through. Now from this two things can
[107:08] happen. One, they are [snorts] able to
[107:10] find a match and get access to a user's
[107:13] account which is very bad or second they
[107:17] send such a volume of requests to your
[107:19] server that your server cannot handle
[107:22] the load of all these requests per
[107:24] second and your server crashes. This is
[107:26] also bad. So rate limiting is obviously
[107:29] a very important and a mandatory
[107:33] security mechanism for your
[107:35] authentication workflow and also your
[107:37] other endpoints some kind of global
[107:40] endpoint and the general practice is you
[107:42] should be more restrictive when it comes
[107:44] to your rate limiting configurations for
[107:47] your authentication workflows for your
[107:50] authentication endpoints and you should
[107:52] be a little more generous when it comes
[107:55] to your other endpoints. So the
[107:57] configurations for rate limiting uh
[108:00] differs whether it is your
[108:01] authentication endpoint or your general
[108:04] service endpoints. Since we are talking
[108:06] about authentication, it is also
[108:08] recommended to have multiple layers of
[108:11] rate limiting not just a very simple
[108:14] straightforward rate limiting strategy
[108:17] for your authentication endpoints. uh
[108:19] first layer usually is per IP rate
[108:22] limiting which means that you limit how
[108:26] many login attempts can come from a
[108:29] single IP in a given time frame maybe
[108:32] something like 10 attempts per minute.
[108:34] This will help you stop automated
[108:36] attacks. But there are some problems
[108:38] with per IP based rate limiting because
[108:42] in a lot of organizations, universities,
[108:45] the outgoing IP address might match of
[108:48] different different users who are trying
[108:50] from different different devices because
[108:52] all of them go through the same hop. So
[108:55] that will not give you the correct rate
[108:58] limiting metric all the time. And even
[109:00] if you don't consider that with the
[109:02] modern network infrastructure at current
[109:05] times, attackers have techniques to use
[109:09] multiple IP addresses using things like
[109:11] botn nets or proxy networks, VPNs or
[109:15] rotating IPs. There are a lot of
[109:17] exploiting techniques. So IP based
[109:20] limiting does not really work to
[109:22] mitigate advanced attacks. So another
[109:26] strategy that you can implement is per
[109:28] account locking or per account limiting
[109:32] which means you limit how many failed
[109:35] attempts can happen for a single
[109:37] account. So maybe like five failures per
[109:41] 15 minutes should log the account for 24
[109:44] hours unless they contact the support.
[109:47] So this will help you stop attacks that
[109:50] rotate IP addresses or target a
[109:53] particular account. But for this if the
[109:56] attackers use another clever trick which
[109:58] is trying one password let's say
[110:01] something like 1 2 3 4 5 and they try
[110:04] this one password across different
[110:06] accounts. So one attempt at account A
[110:09] one attempt at account B and so on. In
[110:12] that case your per account limiting or
[110:14] per account locking will not work. And
[110:17] since they're anyway using multiple IP
[110:19] address, multiple IP addresses, your
[110:21] first layer of rate limiting which is
[110:23] per IP rate limiting that will also not
[110:26] work and this attack will go through. So
[110:28] for this the last resort that you can
[110:32] implement is global rate limiting which
[110:35] means that how many login attempts your
[110:38] system can take in a given time frame or
[110:42] how many failed login attempts your
[110:44] system can take in a given time frame.
[110:46] So even if the attacker uses multiple IP
[110:48] addresses and tries a single password
[110:50] across a lot of accounts and for your
[110:54] global rate limiting you have configured
[110:55] that in your whole system in 1 minute
[110:58] you will only allow let's say 100
[111:00] attempts per minute your whole
[111:02] systemwide in that case the moment the
[111:05] attacker process the number 100 for
[111:08] their attacking attempt for your
[111:10] password brute forcing your system will
[111:13] raise an alert and you will be able to
[111:16] flag that incident and you can actively
[111:19] try block all those IP addresses. You
[111:21] can try showing capture to all your
[111:24] users to filter out all the genuine
[111:27] users from the malicious users etc etc.
[111:30] Using this layered approach of rate
[111:32] limiting you can prevent two things. the
[111:35] attackers getting access to the account
[111:38] of a genuine user through brute forcing
[111:41] and your servers crashing because the
[111:44] thousands of requests per second the
[111:47] attacker is sending to your server. So
[111:49] rate limiting is obviously a very
[111:51] important strategy whenever we are
[111:53] talking about security. We talked about
[111:55] authentication. Now it's turn for
[111:58] authorization. Again, if you want to go
[112:00] deep into authorization and the
[112:02] mechanics of it, please watch the
[112:05] authentication and authorization video
[112:06] separately. This is solely focused on
[112:09] the issues, the security issues related
[112:12] to authorization. And we already
[112:14] discussed the security issues related to
[112:16] authentication. To briefly explain,
[112:18] authorization basically means while
[112:20] authentication means the identity of the
[112:23] user to identify which row in our
[112:25] database, which row in the users table
[112:27] in our database is associated with the
[112:30] user who is trying to access our system
[112:32] currently. The same way when we say
[112:34] authorization it basically means after
[112:37] we have identified the user after we
[112:40] know exactly which user we are talking
[112:42] about. The next step is what are the
[112:45] permissions of the user? What are the
[112:48] activities that the user is allowed to
[112:51] perform in our system in our web app and
[112:54] in turn in our back end that's basically
[112:56] the difference between authentication
[112:58] and authorization. Now the confusion and
[113:01] when I say confusion I don't mean the
[113:03] obvious confusion which is confusing the
[113:05] definition between authentication and
[113:07] authorization. I'm pretty sure any
[113:09] engineer can easily understand what is
[113:11] the difference between these two. But
[113:14] the confusion that happens in a
[113:16] technical implementation between
[113:18] authentication and authorization that's
[113:20] where most of these vulnerabilities
[113:22] arise that is related to authorization.
[113:24] For example, I'll take a very realistic
[113:26] scenario that I often see in code bases.
[113:29] Most probably we have already discussed
[113:32] all these things. But we have a routing
[113:34] layer. This is the first entry point of
[113:36] our backend system. From routing layer,
[113:39] we go to handlers which deals with
[113:42] things like request body parsing and
[113:45] validation and passing all the validated
[113:48] data to our service layer. And our
[113:50] service layer interacts with our
[113:52] repository layer. Okay. So usually what
[113:54] happens we place our authentication
[113:57] middleware which is like require o
[114:00] something like this. We place this at
[114:02] the routing layer after finding out
[114:05] which route the user is trying to access
[114:07] because for login routes and for some of
[114:09] the public routes we do not need the
[114:12] user to be authenticated. So depending
[114:14] on what routes the user is trying to
[114:17] access, we place this middleware which
[114:19] checks if it is stateful authentication,
[114:21] the presence of the cookie with the
[114:22] session ID and the validity of that. And
[114:25] in case of stateless authentication, it
[114:27] checks for the JWT token in the
[114:29] authorization header and the validity of
[114:31] that. If there is something wrong in
[114:33] there, it throws either 401 403 back to
[114:35] the user asking the user to properly
[114:38] authenticate. Now this happens at the
[114:40] routing layer. After this point, what
[114:42] happens? The confusion arises here. The
[114:45] confusion is once the user is
[114:47] authenticated, we have this false sense
[114:50] of security that now that we know the
[114:54] user is our own platform's user and we
[114:58] already have the data about the user, we
[115:00] have already authenticated the user. Now
[115:03] the user is allowed to access any parts
[115:06] of any of the systems, right? The
[115:08] handler, any kind of handler, any kind
[115:09] of service, any kind of repository. Of
[115:11] course, we place some very obvious
[115:14] authorization related checks also at the
[115:17] routing layer, which is things like if
[115:19] the user is a member or the user is an
[115:22] admin or the user is a super admin etc
[115:25] etc. Or if we go a little bit more
[115:28] granular, if the user has access to the
[115:31] read permission on the entity books, if
[115:34] the user has access to write permission
[115:37] the entity books, things like that. If
[115:40] we are going more granular on the
[115:42] authorization layer. Okay, again that is
[115:45] still at the routing layer but the
[115:47] confusion the security vulnerabilities
[115:49] that arise at the service and deposit
[115:52] layer because because let's say at our
[115:55] routing layer we have a require o
[115:57] middleware which properly authenticated
[115:59] the user. We checked that the user has a
[116:02] proper session ID in the cookie and the
[116:05] user is authenticated. In the next
[116:07] layer, we also check the authorization
[116:09] of the user which is the user has the
[116:11] permission of read books is a granular
[116:15] permission which states that this
[116:17] particular user has the permission to
[116:19] have read access on the entity books in
[116:22] our database. Okay. Now finally we let
[116:24] the user pass to our handler layer
[116:26] service layer repository. Now the API
[116:28] the particular endpoint that the user is
[116:31] trying to access is this one / books
[116:34] with a search parameter which says id
[116:37] equals to something like five. Now what
[116:40] is happening here in our web app in our
[116:43] front end we have an interface here
[116:45] where we are showing a list of books to
[116:48] the user and there is a search bar here
[116:50] and there are some filters here and in
[116:52] the filters there is one particular
[116:55] filter where they can pass multiple book
[116:57] ids here and we will only show the
[117:00] details of those books here. We will
[117:02] only show the books in the table which
[117:05] matches one of these ids. Since the user
[117:08] selected or passed the ID five here our
[117:11] front end made an API call and this is
[117:14] the API for that which is /books in a
[117:16] search parameter we are saying ID equals
[117:18] to 5. And this again at the first entry
[117:22] level it hit our routing layer. We check
[117:25] the authentication check the
[117:26] authorization with the granular
[117:27] permission. And finally in the service
[117:29] method we call the repository layer and
[117:32] this is the final query that we ran
[117:34] which is select star from books where id
[117:38] equals to this is the final query we run
[117:40] and whatever the result that we got we
[117:42] returned back to our front end and the
[117:45] user was able to see here. Okay that was
[117:47] the whole experience. Now the problem
[117:49] here is yes this part the problem was
[117:53] this particular book id the book number
[117:55] five this is not a resource and not an
[117:59] entity which was created by the user for
[118:02] which the user has access to which means
[118:05] the book five is not of this user but
[118:07] since they pass this particular ID in
[118:10] the filter and we call the API and since
[118:12] in the API layer we are not doing an
[118:14] authorization check. So what we should
[118:16] have done is after this query we should
[118:18] have wrote and user id equals to what is
[118:23] context dot user ID. Whatever user ID
[118:25] that we were able to fetch at our
[118:28] authentication reader we store it in our
[118:30] request context and we have to match
[118:32] that in our database query to make sure
[118:35] that we only return the books for which
[118:39] the user has access to. Now this is the
[118:42] kind of confusion that I'm talking
[118:44] about. Just because the user was able to
[118:47] pass the authentication check, just
[118:49] because the user was able to pass
[118:51] authorization check of having read
[118:53] access to books does not mean they have
[118:55] access to all books in our system. So in
[118:58] our database layer for every single
[119:00] query we have to deliberately think what
[119:03] are the entities exactly that the user
[119:05] has access to. on a high level uh
[119:07] because of this kind of confusion a lot
[119:10] of authorization related vulnerabilities
[119:12] arise. So let's talk about a a few
[119:15] famous ones for which we have already
[119:17] named those vulnerabilities. The first
[119:19] kind of vulnerability is broken object
[119:22] level authorization or in short BA. Now
[119:26] this vulnerability which is called
[119:28] broken object level authorization. This
[119:30] is exactly the scenario that I mentioned
[119:32] above. Just a fancy way of describing
[119:34] it. Which means that our system does not
[119:37] check the authorization of a user on
[119:39] entities on database level. It just
[119:41] checks the authentication and
[119:43] authorization during our routing layer
[119:45] but does not check it at our repository
[119:47] level. So that kind of scenario can
[119:50] cause this vulnerability which is called
[119:51] broken object level authorization. Now
[119:53] this scenario I explained sounds a
[119:56] little harmless but someone with more
[119:58] technical knowledge what they can do
[120:00] they can write a script they can iterate
[120:02] through all possible ids of books in our
[120:05] system but instead of books it can also
[120:07] be invoices or payment related
[120:09] information in our database and they can
[120:11] download every single invoice from our
[120:13] system they can get a hold of all users
[120:16] financial data and they can also modify
[120:20] they can also tamper with the invoice
[120:22] URLs uh account numbers etc. A lot of
[120:25] damage can be done if we are not careful
[120:28] about broken object level authorization.
[120:30] So how do we actually fix this? How do
[120:33] we fix BA? As I have already mentioned,
[120:36] the fix is pretty simple, pretty
[120:39] intuitive, which means that even though
[120:41] we check authentication at the routing
[120:44] layer, even though we check
[120:45] authorization at the routing layer for
[120:47] entity level, which is read invoices,
[120:49] for example, in our repository layer, in
[120:51] our service layer, we also have to make
[120:54] another check, which means that don't
[120:56] just fetch invoice number five, don't
[120:59] just fetch book ID with ID 5. fetch
[121:02] books or fetch invoices with ID5 and
[121:06] where the created user ID or the user ID
[121:09] also matches the user ID that we were
[121:11] able to extract the authentication layer
[121:14] which means we stored the user ID in the
[121:16] context and we have to match that in our
[121:18] database query. So what we are saying
[121:20] instead of just fetching the book with
[121:23] ID 5 we are fetching the book with ID 5
[121:26] which also belongs to this user or which
[121:29] also can be accessible to this user. We
[121:32] are mindful about authoration till the
[121:35] last point of access which is the
[121:37] repository layer. We don't end up with
[121:39] our false sense of security from the
[121:41] routing layer. We have to take it all
[121:43] the way towards our repository. That's
[121:45] the way to prevent this broken
[121:47] authorization issue. Now the second
[121:49] important thing which is a very subtle
[121:51] thing here is and I have seen this in a
[121:53] lot of real world systems is backend
[121:55] engineers they try to provide a very
[121:57] good user experience because they are
[121:59] only thinking about the happy path about
[122:02] their own front end they don't entertain
[122:04] the scenario of an attacker trying all
[122:07] these combinations so some engineers
[122:09] what they do when they get an API
[122:12] request let's say with invoice ID 5 an
[122:15] API which is supposed to fetch the
[122:18] invoice invoice details with the id
[122:19] five. So what they do they try to fetch
[122:22] the invoice details with some kind of
[122:24] dbquery db.query something something and
[122:27] they find this particular invoice
[122:29] entity. Then at the next step what they
[122:31] do they check if the context dot user is
[122:35] equals to invoice dot user ID they have
[122:38] this condition. If this condition does
[122:40] not match they throw an 403 error which
[122:44] means forbidden. Now technically this is
[122:47] right. We are supposed to throw 43
[122:50] errors, forbidden errors whenever we
[122:52] have an issue related to authorization,
[122:54] whenever we have an issue related to a
[122:56] user not having access to a particular
[122:59] entity. But the problem with this is if
[123:02] we return 403, if we return this
[123:05] particular response which is forbidden,
[123:07] we are confirming the fact that this
[123:10] particular invoice, the invoice number
[123:12] five, which the attacker, if they have
[123:14] malicious intention, they most likely
[123:16] have guessed. They don't know for sure
[123:19] that this particular ID exists or not.
[123:22] they have guessed this ID and they're
[123:23] trying to verify if they can get access
[123:26] to this invoice or at least they can
[123:28] make sure this particular invoice exists
[123:31] in our system so that they have other
[123:33] ways to get an access to it. The moment
[123:35] we throw a forbidden error, we are
[123:38] saying that this particular invoice
[123:39] exists in our system but we will not
[123:42] give you access to that. Even though you
[123:44] did prevent an attack there but you also
[123:47] did some amount of information leakage
[123:51] which can also be destructive over the
[123:53] long run because if you are following
[123:56] this pattern then an attacker can come
[123:58] up with a list of ids 5 17 18 whatever a
[124:03] list of ids and they can enumerate they
[124:05] can call your API in a loop and they can
[124:07] find out these are all the invoices that
[124:10] exist in the system so that they can go
[124:13] ahead and plan another layer of attack
[124:16] something like social engineering attack
[124:17] which involves interacting with humans
[124:20] fooling humans and tricking humans into
[124:22] extracting sensitive details from our
[124:25] system and that is the reason another
[124:27] important point that we have to keep in
[124:29] mind is when it comes to authorization
[124:32] related checks we have to be a little
[124:35] more reserved about it. So ideally in
[124:38] this scenario when we get a API call for
[124:41] an invoice with ID 7 ideally what we
[124:45] should check instead of checking the
[124:48] existence of this invoice in one
[124:50] database query and then checking if the
[124:52] user has access or not then throwing a
[124:54] 403 forbidden error. Instead of doing
[124:56] all this simply what we can do is we
[124:59] just write a very simple SQL query which
[125:02] just say select star from invoices where
[125:06] id equals to 7 and user id equals to
[125:10] whatever context dot user ID and when we
[125:13] run this since this particular invoice
[125:15] this does not belong to this user what
[125:17] we'll get no rows and when we get no
[125:20] rows error by default what we do we
[125:22] return a 404 which is not found not
[125:25] found response code back to our client.
[125:28] And since we return not found as a
[125:31] response for this particular query, the
[125:33] attacker, they cannot tell the
[125:35] difference between an invoice that does
[125:37] not exist in our system versus an
[125:39] invoice that exists in our system but
[125:42] that belongs to someone else. If they
[125:44] can make sure if they can verify point
[125:46] number two, they can resort to other
[125:49] layers of attack. Other layers of attack
[125:51] which is mostly social engineering. Now
[125:53] that they cannot differentiate between
[125:56] these two, they cannot tell if the
[125:57] invoice exists in our database in the
[125:59] first place which in turn helps
[126:01] preventing the other layers of attack
[126:04] since we stopped them at the root level
[126:06] without giving them any kind of
[126:08] information. Now this whole thing this
[126:10] authorization check database query level
[126:13] this needs to happen not just for select
[126:16] queries not just for view queries where
[126:18] we are returning information.
[126:19] [clears throat]
[126:20] This needs to happen for any kind of
[126:22] database query which is either edit
[126:24] which means update or delete or insert
[126:28] any kind of database query that we run.
[126:30] We need to check this authorization of
[126:33] the user at the database level without
[126:36] leaking any information. That is also an
[126:38] important. Now another similar
[126:40] vulnerability another similar
[126:42] vulnerability here is broken function
[126:44] level authorization. Now this is pretty
[126:47] much similar to the above vulnerability
[126:49] which is BA and object level
[126:52] authorization but this has a different
[126:54] angle. So this is more about restricting
[126:57] the access to functions as compared to
[127:00] restricting the access to data which is
[127:02] about this DFL is about functions and
[127:06] what kind of functions do we mean are
[127:08] sensitive functions especially the
[127:10] functions which are only supposed to be
[127:13] accessed by our admins. Let's say we
[127:16] have an endpoint which is something like
[127:19] / admin/invoices
[127:22] again. Now this particular endpoint is
[127:24] only supposed to be accessed by the site
[127:27] admin so that they can review different
[127:29] different invoices. They can provide
[127:31] support to the clients whenever there is
[127:33] some kind of issue related to an
[127:36] invoice. Now for this particular
[127:38] endpoint we cannot do this which is this
[127:40] pattern select star from invoices. We
[127:44] cannot put a condition here which is
[127:46] where id equals to five user id equals
[127:50] to context dot. We cannot do that here
[127:52] because the admin needs to see all the
[127:54] invoices of our system. There should be
[127:56] no wear condition. Even if there is a
[127:58] wear condition it should be only for
[128:00] filtering like active invoices or
[128:02] pending invoices etc etc. There should
[128:04] be no authorization related checks here.
[128:06] For that reason this is not a object
[128:09] authorization related vulnerability.
[128:11] This is a function authorization
[128:12] vulnerability which means that let's say
[128:14] we have an admin panel here and in this
[128:17] admin panel we are listing all the
[128:19] invoices by using this type of API which
[128:22] fetches all the invoices of our system
[128:23] and shows it to our admin. Now one
[128:25] clever trick that we did was we did not
[128:28] share this URL which is safe do web.app
[128:32] app whatever is your URL is you did not
[128:35] share this particular URL with anyone
[128:37] only the admin knows this URL but apart
[128:40] from that you don't have any other kind
[128:42] of security mechanism here if the admin
[128:45] knows this URL and as long as the admin
[128:48] is a user of our platform they can go
[128:50] into the admin panel they can login as
[128:52] usual the login flow is same for a
[128:54] regular member and the admin the only
[128:56] difference is the URL the access to the
[128:58] URL once any user is able to login into
[129:01] the admin panel they can call this
[129:03] particular API and they will be able to
[129:05] see all the invoices of our system. Now
[129:08] again this sounds a little stupid but
[129:10] these kinds of vulnerabilities still
[129:13] happen in legacy systems where people
[129:15] try to provide security through
[129:18] obscurity. This is a very famous phrase
[129:22] in the world of web security which means
[129:24] that instead of providing actual
[129:26] security instead of providing robust
[129:28] security what you do you just hide
[129:30] information you just do clever tricks
[129:32] and you just do a lot of assumptions and
[129:36] you just feel this false sense of
[129:38] security that your system cannot be
[129:40] accessed by malicious users or
[129:42] attackers. This is exactly the same
[129:44] case. Just by assuming that no other
[129:46] user has access or knowledge about this
[129:49] URL, our API is safe or our admin panel
[129:52] is safe. That is not the case. This
[129:53] whole setup can backfire. As long as
[129:55] someone monitors your internet traffic
[129:57] and the moment they see this particular
[129:59] URL and they find out that there are no
[130:02] admin level checks in your system, they
[130:04] can call this API independently and they
[130:06] can get a hold of all of your invoices
[130:09] in your system. The mitigation to this
[130:11] is something that we have already
[130:13] discussed. The routing layer we perform
[130:15] authentication and after authentication
[130:17] we also need to perform authorization
[130:19] and in the authorization we not just
[130:22] check the granular permissions in this
[130:24] case which is read invoices which is in
[130:26] our case true. A user who is trying to
[130:30] access their invoices, they also have
[130:32] read invoices permission. And a user who
[130:35] is trying to access all information,
[130:37] which is the admin level function, they
[130:39] will also have this same permission is
[130:41] read invoices. The only difference is
[130:43] the user role. So this user is a normal
[130:47] user which is something like member and
[130:49] the admin will have a role something
[130:51] like admin. So another middleware should
[130:54] be present here. Not just our permission
[130:56] middleware, also the role middleware
[130:59] which makes sure that the user that is
[131:01] requesting access to this function which
[131:03] is requesting access to this particular
[131:05] API has the role of admin. They are
[131:08] authorized to access this particular API
[131:11] as admin. Then only we let them call
[131:13] this function and then only we return
[131:15] all the invoices of our system. That is
[131:17] how we prevent broken function level
[131:20] authorization. Another interesting
[131:22] vulnerability here is indirect object
[131:24] references and broken access control
[131:27] patterns which talks about using
[131:30] sequential ids of your database which is
[131:32] something like 101 102 103 and using
[131:37] these in your APIs something like
[131:39] /invoices
[131:41] slash 1 02 to fetch the invoice
[131:45] information of this particular invoice.
[131:47] Using this pattern enables
[131:49] [clears throat] attackers to guess all
[131:51] the other invoices in our system, the
[131:53] existence of all the other 101 and 103
[131:57] 109 and so on. Since our ids are
[132:00] sequential, since they are predictable,
[132:02] they are prone to all kinds of attacks,
[132:04] all kinds of enumeration based attacks.
[132:07] As long as the attacker can predict the
[132:09] existence of all these invoices in a
[132:12] system, they can plan more number of
[132:14] attacks targeting these. One prevention
[132:17] to this is using uu id as our primary
[132:21] key which is looks something like this
[132:23] here. These are randomly generated and
[132:26] often used as database primary keys.
[132:28] They're also URL friendly etc etc. But
[132:32] using UID also comes with a a couple of
[132:35] performance related issue that you have
[132:37] to read about. But generally UIDs are
[132:40] recommended for this. Okay. Now that we
[132:42] have discussed all this stuff about
[132:44] authorization, try to cover two
[132:47] summarizing points which will cover all
[132:50] these vulnerabilities in a very simple
[132:52] manner. After discussing all these
[132:54] vulnerabilities related to
[132:56] authorization, we can categorize the
[132:58] authorization related attacks into two
[133:00] types. One is horizontal authorization
[133:03] attacks. The other one is vertical
[133:05] attacks. Now this is a very simple
[133:08] mental model a very simple mental
[133:10] framework that you can use instead of
[133:11] memorizing all these different
[133:13] vulnerabilities related to
[133:14] authorization. You can just think it in
[133:16] a very intuitive way. First
[133:17] [clears throat] is horizontal. Now
[133:19] horizontal authorization attacks involve
[133:22] user A getting access to the resources
[133:25] of user B due to some incapability some
[133:29] kind of linkage in our system. is
[133:31] usually happens because we ignore
[133:33] authorization at the database level and
[133:35] we call it horizontal authorization
[133:38] attack because the scope widens here. We
[133:41] talking about different different users.
[133:43] The scope widens here at a system level.
[133:46] That is one kind of attack and under
[133:48] this we have a broken object level
[133:51] authorization that we have discussed and
[133:52] this is also called ID or something like
[133:56] indirect object reference. Both of them
[133:59] mean the same thing. Now what is
[134:01] vertical authorization attack? This is
[134:03] the other case that we discussed which
[134:05] is BFLA which means a user after
[134:08] entering into our system instead of
[134:10] widening their scope horizontally what
[134:13] they do at our system level they widen
[134:15] their scope vertically which means
[134:17] getting access to more of our systems
[134:20] resource instead of other users which
[134:22] was the case when we talked about admin
[134:24] level scenario. So after entering into
[134:27] our system, a user is able to get access
[134:30] to the functions sensitive functions
[134:32] which are only accessible to an to an
[134:34] admin user. So these are the two
[134:37] categories of authorization related
[134:39] attacks that we just discussed. Now to
[134:42] discuss the framework, how do we
[134:45] actually mitigate how do we actually
[134:47] prevent all these authorization related
[134:49] attacks? First thing is you need to
[134:51] centralize your authorization logic. You
[134:53] should not scatter your authorization
[134:56] related checks throughout your codebase
[134:58] where they'll be applied inconsistently
[135:01] or or they are prone to getting
[135:03] forgotten. So you should have a clear
[135:06] authorization layer from where every
[135:09] single request passes through right all
[135:11] your logic related to authorization live
[135:14] in the same place so that it is easy to
[135:16] understand by all engineers in your team
[135:18] and it is easy to maintain and it is
[135:20] easy to scale. Second thing is a very
[135:23] simple framework which is called default
[135:26] deny which basically means that once you
[135:28] have your authorization layer the
[135:31] framework that you should follow is if
[135:33] your authorization logic does not
[135:35] explicitly allow something does not
[135:38] explicitly allow certain permission
[135:39] certain user role or whatever then you
[135:42] should by default deny it. Instead of
[135:44] checking the other way around, you
[135:45] should deny any other kind of conditions
[135:49] which is not explicitly allowed in your
[135:51] logic. This way what happens when you
[135:53] add new resources in your database or
[135:55] new endpoints in your routing layer,
[135:57] they are protected by default. Even
[136:00] though you forget to grant access to
[136:03] them in your authorization layer, but
[136:04] until you do that, they are protected by
[136:06] default. Now that is a very important
[136:09] safety mechanism. Third thing, test
[136:11] authorization specifically which means
[136:13] that don't just test your happy parts. A
[136:16] normal user, a benign user, a genuine
[136:19] user is able to go through the whole
[136:21] workflow correctly and you move on from
[136:23] there. That is not how you should be
[136:25] building systems. You should also test
[136:27] for the edge cases which means that user
[136:30] A should not be able to access the
[136:33] resources of user B. Same way a regular
[136:37] member role user should not be able to
[136:40] access the functions of a user with the
[136:44] role of admin or an unauthenticated user
[136:47] should not be able to access any kind of
[136:51] authenticated resources in your system
[136:53] and should not test these things
[136:56] manually. You should have automated
[136:58] tests in your system. a dedicated test
[137:00] just for authentication authorization
[137:02] which checks for all these use cases
[137:04] because if you test all these scenarios
[137:06] manually most likely there will be some
[137:09] change in your system someday which will
[137:11] break one of these functionalities and
[137:13] since you are manually testing all these
[137:15] things. It cannot be as comprehensive as
[137:18] automated test and you'll miss one of
[137:19] these scenarios and that will leave a
[137:22] huge security hole in your system. If
[137:24] you have an automated test suite, every
[137:26] time a new change is added to your
[137:28] system in your CI/CD pipeline, all these
[137:31] authentication and authorization related
[137:33] test suites are run. And you can be rest
[137:36] assured that your system is still secure
[137:38] as the day you build your authentication
[137:40] authorization system, no matter how many
[137:43] additional changes are added to your
[137:45] system over the time. And the last thing
[137:46] is audit logs. Every time a sensitive
[137:50] resource something like an admin
[137:52] endpoint is accessed you should log that
[137:55] in your audit table that this particular
[137:58] endpoint was accessed at this time stamp
[138:00] by this particular user etc etc. Same
[138:03] way every time an authorization check
[138:05] fails when a user tries to access the
[138:08] resources of user B you should flag that
[138:11] incident and you should log that as a
[138:14] breach event dedicated because if there
[138:17] is someone who's trying to probe your
[138:19] system if there is someone who is trying
[138:20] to break your system you should have the
[138:23] knowledge of that so that you can take
[138:25] advanced preventive measures for those.
[138:27] Okay. Now that pretty much covers all
[138:30] the things that you should know when it
[138:32] comes to authentication and
[138:34] authorization. Moving on to our next
[138:37] major vulnerability which is XSS. It
[138:40] stands for crossside scripting. Now we
[138:43] are going to see a small demo of this
[138:46] towards the end of this video. So before
[138:49] that we'll just briefly explain what
[138:52] this vulnerability means and how does it
[138:54] work as how to prevent it and we'll
[138:56] actually see it live in the demo. to
[138:58] explain crossite scripting. It means
[139:01] that when a malicious user or an
[139:04] attacker [clears throat]
[139:05] they manage to get their JavaScript any
[139:08] JavaScript code or any JavaScript
[139:11] snippet to execute in a user's browser
[139:15] in a genuine users browser in the
[139:17] context of your platform in the context
[139:20] of your front end then this whole attack
[139:22] is called cross-sight scripting. It's
[139:24] still not clear how does it work and why
[139:27] it is so dangerous. So let's cover that
[139:29] part first. Why is it actually
[139:31] dangerous? So we all know that
[139:33] everything that happens in our browser,
[139:35] all the processing that happens to
[139:38] JavaScript. Any kind of computation that
[139:40] runs and JavaScript in the context of a
[139:42] browser can do a lot of things. It can
[139:44] read everything that is happening on a
[139:47] page as long as it has the context of
[139:49] that page including the sensitive data.
[139:52] It can also make API requests to a
[139:55] remote server by impersonating as the
[139:58] logged in user because they have access
[140:01] to the cookie. They have access to the
[140:02] local storage. As long as it is not HTTP
[140:06] only, they have access to the cookie.
[140:08] They can also redirect the user to other
[140:11] pages, pages like fishing pages to fish
[140:14] the credentials of the user. And lastly,
[140:17] they can also alter or they can also
[140:19] change the content of the page to trick
[140:23] a genuine user into thinking the website
[140:26] that they are looking at is a completely
[140:28] different website. To summarize, if an
[140:30] attacker manages to run their code,
[140:34] their JavaScript code in another user's
[140:37] browser exactly as it sounds like, it
[140:39] can be very destructive. Let's look at
[140:41] how this is possible in the first place.
[140:43] The first kind of excss attack that we
[140:46] can talk about is stored excss and this
[140:49] is how it works. Let's say you have a
[140:51] blogging platform and in that platform
[140:54] you have a discussion board a comment
[140:57] system discussion board where users can
[140:59] come and they can post their comments
[141:01] and other users can reply to that
[141:03] comment etc etc. So if you are aware of
[141:07] how markdown rendering works in SPS or
[141:11] in client side JavaScript based
[141:14] applications usually if we want to
[141:16] support markdown in some kind of input
[141:19] then what happens the user writes their
[141:23] comment in markdown let's say they use a
[141:25] hashtag to start an heading so that this
[141:28] is a comment then they use hyphens to uh
[141:32] write bullet points etc etc And when we
[141:35] preview this or when we try to render
[141:38] this as markdown, what we do? We use
[141:41] these libraries, if we are talking about
[141:44] the React ecosystem, the most popular
[141:47] client side libraries for interactive
[141:50] web apps, then what happens? This gets
[141:52] converted into HTML using different
[141:55] different libraries like Remark, Rehype,
[141:58] and they have a plug-in based
[141:59] architecture. So you can customize how
[142:01] this looks and how to style it etc etc.
[142:04] But this is the whole idea. The user
[142:07] writes their markdown in the input and
[142:09] to show that markdown. You convert it to
[142:12] HTML and you provide some kind of
[142:15] styling and you render that HTML by
[142:18] injecting the HTML directly into your
[142:21] DOM node. So we just take that and
[142:24] inject whatever in a div or something
[142:26] like that and whatever the user has
[142:28] typed bullet points they will be
[142:30] converted to something like lists. So an
[142:34] unordered list starting the tag here li
[142:37] first point li second point etc. Then
[142:40] closing the unorder list tag here. So
[142:43] the markdown gets converted to this
[142:46] particular HTML and we actually have to
[142:50] go ahead and inject this into the DOM so
[142:52] that it can be rendered and we can see
[142:55] what the user intended us to see. Even
[142:59] though if you are using these popular
[143:01] libraries like Remar, Hype and React,
[143:03] all the safety mechanisms are already
[143:06] taken care of. But assuming that you are
[143:08] in a scenario where you are doing all of
[143:11] this yourself or maybe we are talking
[143:13] about a legacy system where the user
[143:15] types some kind of markdown or some kind
[143:17] of HTML and you render it by injecting
[143:19] that into the web page and to store it
[143:23] you send the whole converted HTML to
[143:26] your server and the server in our
[143:27] database and the next time the server
[143:29] fetches the server sends it back and the
[143:32] client injects that and shows us in the
[143:35] comment list. Now a malicious user what
[143:38] they can do if they want somehow by
[143:41] tampering with the behavior of this
[143:44] markdown to HTML conversion and finding
[143:46] a hole somewhere they are able to inject
[143:49] a script tag somewhere inside the HTML
[143:52] and since we are taking the whole thing
[143:54] and injecting into the DOM what happens
[143:57] this script tag it starts getting
[143:59] executed as genuine JavaScript code in
[144:02] the context of our platform since that's
[144:04] where this script is injected and that
[144:07] is the reason if [clears throat] you
[144:08] take a look at React and search for
[144:12] dangerously set inner HTML come here in
[144:14] the docs as you can see in order to
[144:17] render this particular HTML what you
[144:19] have to do in react is you have to pass
[144:22] the HTML string inside a attribute which
[144:25] is called dangerously set inner HTML.
[144:27] The reactive has intentionally set the
[144:29] name in a way that you are always warned
[144:32] that when you are setting HTML like
[144:35] this, you are on your own and you have
[144:37] to be careful about XSS attacks since
[144:40] there is a possibility that you are
[144:42] injecting scripts into your web app. So
[144:45] this particular vulnerability happens
[144:48] not because of this practice for
[144:49] injecting HTML into the DOM. that has to
[144:52] be done. If you want to render
[144:54] userdefined markup in our web app, then
[144:57] we have to do some kind of injection.
[144:59] But to prevent that what we should have
[145:03] done, what the server should do is when
[145:05] the server receives this particular
[145:07] markdown, this particular markup
[145:09] structure that the user has typed in the
[145:11] form of a comment, it has to do a step
[145:14] of sanitization, which means it has to
[145:17] look for signs detecting if this can be
[145:20] a potential exploit something like the
[145:23] presence of script tag etc etc. So the
[145:26] server can detect if a script tag is
[145:28] present and it can strip that off and
[145:30] only save the HTML. If the server does
[145:32] not do that then your web app your
[145:35] platform is prone to an XSS attack
[145:38] especially a stored XSS attack because
[145:42] every user who ends up viewing that
[145:45] particular comment the script tag will
[145:48] start running in their browser. Now the
[145:50] moment the script starts running in
[145:52] their browser, the attacker who has
[145:54] written the script, they can send all
[145:56] their session cookies, all their local
[145:58] storage information to a server which is
[146:00] controlled by the attacker and they can
[146:03] view all those sessions and they can if
[146:05] they want hijack those sessions also or
[146:08] they can also retype the user to a
[146:10] fishing page and steal their
[146:11] credentials. So there is a lot of damage
[146:14] that can be done here. So you have to be
[146:15] very careful about whenever you are
[146:18] injecting HTML structure into your web
[146:21] app and you have to make sure that when
[146:22] you're storing that user provided markup
[146:25] you are doing proper sendation. There
[146:27] are also different types of excss called
[146:30] reflected XSS which deals with rendering
[146:33] the script tag in your URL. There is
[146:35] also DOM based XSS which is pretty much
[146:39] the same as the scenario that we just
[146:41] discussed setting the inner HTML
[146:44] property of your web app. But to
[146:46] summarize all these different kinds of
[146:49] XSS attacks the cross site scripting
[146:52] attacks all of them happen for a single
[146:55] reason. The root cause for all of these
[146:58] vulnerabilities is userdefined
[147:01] content being treated as code rather
[147:05] than data. Again, this is similar to SQL
[147:08] injection attack where the
[147:11] vulnerabilities happened because of the
[147:14] confusion between code and data. And
[147:17] accesss is pretty much the same but
[147:19] instead of happening at the server layer
[147:22] instead of happening at the SQL or
[147:24] database layer it happens in the user's
[147:26] browser. When a user provided data when
[147:30] put into a particular languages context
[147:33] in this case our HTML and JavaScript
[147:36] combined gets treated as code instead of
[147:40] what it was meant for which is data.
[147:42] That is exactly when XSS attacks arise.
[147:45] The easy prevention for this is
[147:47] obviously sanitization in your
[147:49] validation layer. Make sure whatever
[147:51] user provided content that you are
[147:53] dealing with that you're storing you are
[147:55] properly sanitizing it before storing it
[147:57] in your database. The point appears here
[148:00] again that every time you are dealing
[148:02] with user provided content. It does not
[148:05] matter whether it is a user provided
[148:07] search query. It does not matter whether
[148:10] it is user provided HTML or an image
[148:13] which can be of a very big size. Every
[148:16] time you are getting something from the
[148:18] user either you're storing it in case of
[148:20] this or you are processing it using your
[148:22] database or you are doing some kind of
[148:24] file handling every time you're dealing
[148:26] with users data you have to be very
[148:28] mindful very careful about how you are
[148:31] handling it. What kind of access you are
[148:32] giving what kind of resources you are
[148:35] spending on this particular operation.
[148:37] If you do that then you can get out of
[148:39] 99% of vulnerabilities very easily.
[148:42] Another prevention here and the
[148:43] technical prevention is CSP is also
[148:46] called as content security policy. Now
[148:50] content security policy is provided by
[148:53] your browsers. This is an HTTP header
[148:56] which is sent by your server back to
[148:59] your browser. And the purpose of this
[149:02] particular SP header is your server
[149:04] tells your browser exactly what kind of
[149:07] resources it is supposed to execute and
[149:10] what kind of resources it is supposed to
[149:12] block. Okay, very clear instructions
[149:14] about the what kind of resources it can
[149:16] actually start executing, what kind of
[149:18] resources it should trust. So you can
[149:21] specify using your server things like
[149:23] only run scripts from these specific
[149:26] sources from these specific domains
[149:29] which are coming from our domains or you
[149:31] can specify that don't run inline
[149:35] scripts at all. No inline script which
[149:37] means our earlier attack which was
[149:39] caused by injecting a script into our
[149:43] DOM. this will completely get blocked
[149:45] since you saying that don't run any kind
[149:48] of inline scripts in the context of our
[149:50] web app. So using CSP is also a very
[149:53] robust fix for these kinds of situations
[149:56] for dealing with XSS attacks. You can
[149:58] also specify from what domains you are
[150:01] supposed to load images from. If the
[150:04] images are from a different domain then
[150:06] you'll also get an error from CSP. so
[150:09] that even if a malicious user is able to
[150:12] inject some kind of script tag into your
[150:15] browser, the browser will block it
[150:18] immediately. It will not let it run in
[150:21] that context at all. Now, one thing to
[150:23] focus here is the CSP, the content
[150:25] security policy that is provided. This
[150:27] is not actually a prevention. This is
[150:30] just one way to fight if you have any
[150:34] kind of XSS vulnerability. The core
[150:36] reason for which your site is vulnerable
[150:39] to accesses that you have to fix
[150:40] yourself first by properly sanitizing
[150:43] your user provided inputs and
[150:45] everything. But CSP is configured just
[150:48] in case you forgot just in case there
[150:51] was a very remote edge case which let an
[150:54] excss attack to pass through. In that
[150:56] case CSP can your last line of defense
[150:59] but it is definitely not a prevention.
[151:02] So you should be doing all kinds of
[151:04] prevention and in the end you should
[151:06] trust CSP to block any kind of attacks
[151:08] that that passes through all your
[151:10] defenses. There is another category of
[151:12] attack which is called CSRF
[151:15] also known as cross-sight request
[151:18] forgery and I just want to mention this
[151:21] very briefly because in my opinion CSRF
[151:24] is not a major threat to modern web
[151:28] applications. We cannot say that this is
[151:30] non-existence because we still have
[151:32] legacy systems. We still have outdated
[151:34] practices in a lot of systems. But as
[151:36] long as you are working with latest
[151:38] technologies and using decent libraries
[151:41] and frameworks, most likely you are not
[151:43] going to face CSRF attacks. But just to
[151:46] cover it in theory, CSRF works because
[151:50] of the cross site nature of cookies.
[151:54] Basically when you visit a particular
[151:57] website what happens? Your browser
[152:00] stores cookies for that site. This
[152:02] particular website and when you make a
[152:04] request to that site your browser
[152:07] automatically includes those cookies in
[152:10] the next request. And this whole thing
[152:12] happens even if the request originates
[152:15] from a different site. For example, if
[152:17] we take a realistic destructive
[152:19] scenario, you are logged into your
[152:22] bank's site and your browser, it has a
[152:26] cookie for let's say bank.com and now
[152:30] when you visit another site which is a
[152:33] malicious site created by an attacker
[152:35] and the domain is evil.com either
[152:38] through a fishing link or any kind of
[152:41] genuine web browsing and when you land
[152:44] in this particular website there will be
[152:46] a form which will get autosubmitted or
[152:50] there might be some kind of image tag
[152:52] with an URL that triggers some kind of
[152:54] javascript which submits the form for
[152:56] you. Now this evil.com it will trigger a
[153:00] code snippet where evil.com is making a
[153:03] request to bang.com and since it is your
[153:07] browser which is making the request to
[153:09] bang.com even though the context is
[153:11] evil.com from where you are originating
[153:14] this request from but it is still your
[153:16] browser and that is the reason your
[153:18] browser will include the cookie or
[153:21] bank.com in this particular request and
[153:23] since the cookie was included the server
[153:25] of bank.com it will see the request as a
[153:28] genuine request and it will let it get
[153:29] through and by using this whole workflow
[153:32] the malicious user the one who created
[153:34] evil.com they can perform some kind of
[153:37] destructive actions but again as I have
[153:39] already mentioned CSRF is not one of the
[153:42] major threats that you should be
[153:43] worrying about as long as you are using
[153:45] modern technologies and modern libraries
[153:47] another reason I say this is not a major
[153:49] threat is because the same site cookie
[153:52] config that we discussed in the
[153:54] authentication section where It is
[153:56] recommended that you always set this
[153:59] either as strict or if your front end or
[154:01] back end are in the different domains,
[154:03] you can set it as lax. By default, our
[154:06] modern browsers set the same site config
[154:08] as lax. And unless your same site config
[154:11] is none, you're by default protected
[154:14] against the CSRF attacks. And the next
[154:17] point of defense is our coarse config.
[154:20] Now course is definitely not a security
[154:23] mechanism but using course what happens
[154:26] typically our backend they have course
[154:30] configs and it checks if the request
[154:33] that we are receiving it is coming from
[154:35] a request that is own front end. If it
[154:38] is not then we do not set the course
[154:40] header and the browser of the client
[154:43] blocks that particular request. Now that
[154:45] is another not a very robust prevention
[154:47] but it is still a line of defense
[154:49] against CSRF attacks. So that's one of
[154:51] the reasons worrying about CSRF attacks
[154:54] does not make a lot of sense at least
[154:56] with our current technologies, libraries
[154:59] and frameworks. So we are just going to
[155:01] mention it briefly and move on from here
[155:03] to the next section. So far we have
[155:06] mentioned and discussed different kinds
[155:08] of vulnerabilities, how they work and
[155:10] how to prevent them etc etc. Lastly, we
[155:13] will discuss a few practices which can
[155:17] turn destructive which can create
[155:19] security holes in your system and how to
[155:21] prevent those and how to think about
[155:23] those. The first thing is
[155:25] misconfiguration. Misconfiguration in
[155:27] your system can also open a lot of
[155:30] security holes. For example, let's talk
[155:32] about secrets management. The most
[155:34] abused concept in back end secrets
[155:37] management. And when we say secrets, we
[155:40] mean things like API keys or database
[155:43] passwords or encryption keys or JWT or
[155:48] whatever technology that we are using or
[155:50] authentication secrets or secret. So one
[155:54] obvious security vulnerability is which
[155:56] I don't think anyone does these days is
[155:59] storing any kind of secret in our source
[156:01] code, right? which gets committed into
[156:04] git and that in turn lands in GitHub or
[156:07] Bitbucket or GitLab whatever version
[156:10] control system that you're using. And
[156:12] the moment that happens, everyone who
[156:14] has access to your GitHub repository,
[156:16] your Bitbucket repository or your GitLab
[156:19] repository, they can now see all your
[156:21] secrets. They can access your database.
[156:23] They can access all your external
[156:24] services using the API keys. They can
[156:26] also mess with users data using the
[156:29] authentication secrets and the
[156:30] encryption keys. So making sure all your
[156:33] secrets always live in environment
[156:35] variables either using things like or
[156:39] using some kind of external secret
[156:40] management like AWS parameter store or
[156:44] vault is from hashior etc. There are a
[156:46] lot of services these days. So always
[156:48] make sure any kind of secret does not go
[156:51] into your version control system. Even
[156:53] if a secret gets leaked into your VCS or
[156:57] your GitHub and you go ahead and delete
[157:00] that, that is still in your commit
[157:02] history. Someone who goes back in the
[157:05] commit history, they can still access
[157:07] that particular secret. So the moment
[157:09] you accidentally commit your secret into
[157:12] your VCS into GitHub, you should go
[157:13] ahead and rotate that secret or delete
[157:16] that secret and create a new one. Okay,
[157:18] one of those things that you have to
[157:19] keep in mind when you're talking about
[157:21] security. The second kind of
[157:22] misisconfiguration that we should talk
[157:24] about is debug mode in production in our
[157:28] live environment. Typically when we are
[157:30] developing in our local writing code in
[157:33] our local our logging mode our logging
[157:35] mode is set at debug level. What that
[157:38] means is we log all kinds of data in our
[157:42] in our standard output things like very
[157:44] detailed error messages with stack
[157:47] traces. Now stack traces itself contain
[157:50] a lot of information about how our
[157:52] functions are named, how our files are
[157:55] named, how our code is structured etc.
[157:57] Same way we also print a lot of
[157:59] information about our databases. Things
[158:02] like the explicit SQL query, the
[158:05] database P configs, the database
[158:07] transaction related information, all
[158:09] these things that get printed in our
[158:13] local standard output or in our local
[158:16] terminal. Ideally when we go to
[158:18] production the log level is set to info
[158:21] which means we only log the information
[158:24] related stuff for our production server
[158:27] which means all these things the error
[158:29] stacks the database query logs and the
[158:32] whatever debug logs that we are printing
[158:35] for example users sensitive information
[158:37] etc etc all these things they never show
[158:39] up in production logs they are only
[158:42] meant for our local as long as our log
[158:44] level is set to debug That's only when
[158:47] they'll show up otherwise they'll never
[158:49] get printed. But if we don't configure
[158:51] the log level specifically at info level
[158:54] and anything which is not debug level in
[158:57] our production in our live environment
[158:59] all these informations are all these
[159:01] information are going to show up in our
[159:03] logs and if and when log production logs
[159:07] get breached the attacker can get a lot
[159:09] of information about how our code is
[159:11] structured what are the sensitive data
[159:13] about the user what is the sensitive
[159:14] data about database etc. So it is
[159:17] important that you are mindful about
[159:19] your log levels. What is the log level
[159:22] of your production environment? What is
[159:23] the log level of your local environment?
[159:25] And what is the log level of your
[159:26] staging environment? That is another
[159:28] misconfiguration that can cause a
[159:30] security hole in your system. The third
[159:32] one is security headers. Security
[159:35] headers. Now when it comes to security
[159:37] headers, we have already talked about
[159:39] CSPs which tell your clients what kind
[159:42] of JavaScript it can execute in your
[159:44] platform's context. There are some other
[159:47] HTTP headers which help us prevent a lot
[159:50] of security related issues. Things like
[159:52] frame options which when properly
[159:55] configured it prevents other sites,
[159:58] other websites to embed our website
[160:00] inside an iframe and which in turn helps
[160:04] our users from being the victim of
[160:06] fishing attacks. Because if we do not
[160:08] properly configure Xframe options, an
[160:10] attacker can configure our website and
[160:13] they can show our website inside an
[160:15] iframe. But using a technique called
[160:17] clickjacking or any kind of other
[160:19] JavaScript code that is running behind
[160:22] the scenes, they can capture the user's
[160:24] credentials and they can do a lot of
[160:26] stuff depending on the users interaction
[160:28] on that site. Since the site itself is
[160:31] in control of the attacker, but in an
[160:33] separate iframe they are hosting our
[160:35] website. There are a lot of different
[160:37] kinds of attacks that can be planned
[160:39] there. Similarly, there are other
[160:40] security headers and these days pretty
[160:43] much all the web frameworks does not
[160:46] matter whether you are using NodeJS,
[160:47] Express or Golang, Echo, Jin, Python,
[160:50] Django, whatever web server framework
[160:53] that you're using. All of them provide
[160:55] radius security middleares which when
[160:58] configured is just a oneline change. All
[161:00] these industry standard security headers
[161:03] are configured for you. you don't have
[161:05] to manually configure each of them as
[161:07] long as you use these modern middleares.
[161:10] So that's pretty much all that I wanted
[161:12] to discuss about security in the context
[161:15] of back end. Now finally putting all of
[161:18] this into perspective, what I want to
[161:21] say is every vulnerability that we
[161:24] talked about and there are others there
[161:26] are hundreds and thousands other
[161:28] vulnerabilities. They are all about the
[161:31] same fundamental thing which is
[161:32] boundaries. So data crossing boundaries
[161:36] between systems or between privilege
[161:38] levels, between programming languages,
[161:40] between different markup structures, any
[161:43] kind of boundary. Whenever data crosses
[161:45] any of these boundaries or any of these
[161:48] trust zones, you have to be very
[161:50] careful. We have to be very mindful
[161:52] about what exactly is happening in your
[161:54] system because every time we have
[161:56] crossed a boundary, that's when we have
[161:59] encountered a vulnerability. For
[162:00] example, things like SQL injection where
[162:03] untrusted input coming from the user
[162:05] that crossed into the boundary of
[162:08] database query language. Same way when
[162:10] we were talking about XSS cross-ite
[162:12] scripting that crossed the boundary of
[162:15] users markdown into the boundary of
[162:18] HTML. Same way for broken authorization
[162:21] the requests cross the boundary of what
[162:24] different users should access. So the
[162:27] tip here is every time you're writing
[162:29] code ask yourself where is data crossing
[162:32] a boundary. What assumptions am I making
[162:35] about the data? And what if those
[162:38] assumptions are wrong? If you ask
[162:41] yourself these three questions
[162:42] repeatedly every time you encounter data
[162:45] crossing boundaries then I can promise
[162:47] you that you can avoid 99% of the
[162:51] vulnerabilities that modern backend
[162:54] applications suffer from. And another
[162:56] thing is no single kind of defense is
[162:59] perfect. So you always have to think in
[163:02] layers. For example, your first layer of
[163:05] defense and this I have stressed in so
[163:08] many videos. It should be input
[163:10] validation. Always validate every single
[163:13] thing that is coming into your system
[163:16] which is the first entry point for your
[163:18] back end which happens after the route
[163:20] is matched. At that point you have to
[163:23] strictly validate every single thing
[163:25] with as many conditions as possible. The
[163:28] final data that leaves your validation
[163:30] layer and reaches your handler layer
[163:32] should be in exactly the structure that
[163:35] you expect it to be. There should be no
[163:37] surprises from that point on. That is
[163:40] your first line of defense. The second
[163:42] is parameterized operations. Always use
[163:45] APIs that provide explicit parameters.
[163:48] Whether we are talking about databases
[163:51] or we are talking about OS level
[163:53] functions like file operations etc etc.
[163:56] Always use predefined framework defined
[163:59] or your programming language defined
[164:01] functions instead of just constructing
[164:03] the commands by string concatenation.
[164:06] Then authorization checks verify every
[164:08] access at the point of access. Since for
[164:11] the broken object level authorization
[164:14] vulnerability what we did we verified
[164:17] the authorization of the user at the
[164:19] routing layer but the actual access was
[164:21] at the repository layer and that's why
[164:24] the vulnerabilities happened there. So
[164:26] always verify the access at the point of
[164:28] access. You have to be mindful about
[164:31] where exactly the authorization point of
[164:33] access is and you have to check the
[164:35] access there instead of a couple of
[164:37] layers upstream. Then security headers
[164:40] and policies you have to configure your
[164:43] browsers and your servers so that they
[164:45] can limit the damage in case something
[164:48] fails. For example, things like course
[164:50] CSP and security headers all these
[164:53] things they are not very robust defense
[164:56] mechanisms. But in case some kind of
[164:59] attack passes through your first line of
[165:02] defenses, then these secondary
[165:04] mechanisms can help you tone down the
[165:08] scope of the attack. Then monitoring and
[165:10] logging. Always monitor any kind of
[165:12] suspicious activity and log them
[165:14] properly. Send them to your login
[165:16] service, raise alerts, etc. That should
[165:18] be very obvious. And the whole point of
[165:20] this is maybe there can be some kind of
[165:23] weakness in one of these layers. But if
[165:25] you have multiple layers of the security
[165:28] then an attacker has to bypass all these
[165:31] layers at once before they can cause any
[165:35] harm to your system which has very less
[165:37] amount of chances. So the last thing
[165:39] that I want to mention is security is
[165:42] not about learning a couple of
[165:44] techniques or or a feature that you just
[165:47] learn and go and implement. Security is
[165:50] more about being paranoid about your
[165:53] systems and the mindset that you bring
[165:56] before writing every single line of
[165:58] code. So always think about boundaries,
[166:01] always think about assumptions. And one
[166:03] last thing that I want to mention here
[166:05] is if you want to learn more about
[166:08] security explore in depth, there are two
[166:11] resources that you can take a look at.
[166:13] First thing is port sugar academy. Now
[166:17] this is the company that has created the
[166:20] tool which is called BSU which is a very
[166:23] famous ethical hacking tool, penetration
[166:26] testing tool and and this port sugar
[166:28] academy has a very comprehensive catalog
[166:31] about a lot of vulnerabilities how they
[166:35] work with practical labs and the theory
[166:38] behind it the computer science behind it
[166:40] and everything. You can also recognize a
[166:42] lot of vulnerabilities that we talked
[166:44] about things like SQL injection
[166:46] cross-ite scripting CSRF and clickjing
[166:50] SSRF and OS command injection that we
[166:54] talked about also authentication related
[166:56] vulnerabilities oath related
[166:57] vulnerabilities JT attacks and a lot
[167:01] more that is beyond a video like this
[167:04] that you can explore here and the best
[167:06] part is all of this is completely free.
[167:08] There are no charges, no hidden charges
[167:11] here. I have personally learned a lot
[167:13] about web security and security in
[167:15] general from this particular resource.
[167:17] So I hope you can spend some time and
[167:20] learn more way more than what I was able
[167:22] to cover in this particular video. Then
[167:25] we have OASP a security focused
[167:28] foundation and OASP top 10
[167:31] vulnerabilities. It is a very famous
[167:33] list of current setup vulnerabilities
[167:36] that modern systems suffer from. They
[167:39] keep publishing this list every few
[167:41] years. So the current list is something
[167:44] like this. On the top we have broken
[167:46] access control which covers things like
[167:48] BA, BFA, all these things that we talked
[167:50] about. There is security
[167:51] misconfiguration that we discussed and
[167:54] an injection which covers OS command
[167:56] level injection, SQL injections and a
[167:59] lot of vulnerabilities and how severe
[168:01] they are the real world instances of
[168:03] those all of them are listed here. Now
[168:06] there is a resource called OASP cheat
[168:08] sheet which is again a very good
[168:11] resource that you can take a look at to
[168:14] learn about a specific concept. For
[168:16] example, if we go to let's say
[168:20] authentication here, then you'll find a
[168:22] lot of information about what are the
[168:24] good practices that you should follow
[168:26] during authentication, what are the bad
[168:28] practices, what are the security threats
[168:30] that you should be aware of and they
[168:32] cover a wide variety of domains when it
[168:35] comes to security. Let's say if you go
[168:37] to session management then here you'll
[168:39] find a lot of important information a
[168:42] lot of useful information about what are
[168:44] the best practices what are the industry
[168:46] standards that you should follow while
[168:49] working with sessions how to manage
[168:51] sessions the importance of session ID
[168:54] why it has to be a cryptographically
[168:56] secure pseudo random number generator
[168:59] what are the conflicts of that and a lot
[169:01] more information you can find a lot of
[169:03] information for a lot of security
[169:05] related I have personally gone through
[169:07] all of these multiple times over the
[169:09] years and this has been excellent in
[169:12] building the security mindset by
[169:14] covering different domains by keeping a
[169:17] single goal in mind which is security
[169:19] but coming at security from different
[169:21] different domains that opens up a
[169:24] completely new perspective in your mind.
[169:27] So just wanted to share these two
[169:29] resources with you because of course
[169:30] this video by no means is comprehensive.
[169:34] Security as I have already mentioned is
[169:36] a very huge concept very huge domain.
[169:38] The goal of this video was just to make
[169:40] you aware of some of the things that you
[169:43] should think about while building your
[169:45] back end. And I have shared these
[169:47] resources so that you can independently
[169:49] do a lot more reading on security and
[169:52] understand these concepts a lot more
[169:54] deeply better than I was able to
[169:56] explain. Okay, that's pretty much all I
[169:59] had to say about security.```
