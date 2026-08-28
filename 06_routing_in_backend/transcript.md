# Transcript — 6. What is Routing in Backend? How Requests Find Their Way Home

- **Channel:** Sriniously
- **URL:** https://www.youtube.com/watch?v=SubuU1iOC2s
- **Duration:** 24:03 (1443s)
- **Uploaded:** 2024-12-09
- **Source:** YouTube auto-generated (ASR) captions, fetched via yt-dlp json3 track, formatted as `[m:ss] text`.

## ASR quirks (noted once here, not corrected inline below)

The auto-captions garble several proper nouns and words. These are resolved by cross-referencing the on-screen video (full-resolution frame capture), not by guessing:

- **"BB Suite"** ([2:02]) → **Burp Suite** (Community Edition v2024.8.5) — a web-proxy / HTTP-debugging tool. Confirmed from the on-screen window title "Burp Suite Community Edition v2024.8.5 – Temporary Project".
- **"goang"** ([7:22]) → **Golang** (Go).
- **"petch"** ([12:34], [8:22]) → **fetch**.
- **"quy parameters"** ([15:05]) → **query parameters**.
- **"get or patching"** ([2:28]) → most likely **"GET or POST-ing"** (the sentence is contrasting the two HTTP methods used in the demo, GET and POST).
- **"SL a/ V3 SL products"** ([22:39]) → the on-screen demo actually fires a request to **`/api/v3/products`** (confirmed in Burp Suite's HTTP history and in the "Fetch Products (v3)" button of the demo app), so this is almost certainly ASR mishearing "/api/v3/products" as "/a/v3/products".
- **"Ser"** ([17:32]) → **server** (cut off).
- Minor stray words/repeats typical of auto-captions (e.g. "Maps", "Handler", "Behavior" capitalized mid-sentence, "1 2 3" for "123") are left as-is below since they don't obscure meaning.

## Full transcript

[0:00] next we have is routing in the previous
[0:02] video we talked about different HTTP
[0:04] methods and how they are important in
[0:07] the HTTP semantic so in a way all these
[0:09] HTTP methods they describe your intent
[0:13] which we already talked about and you
[0:14] can say these HTTP methods they express
[0:17] the what of a
[0:20] request your intent your action what do
[0:23] you want to do on that particular
[0:25] resource or what do you want to tell
[0:27] your server that your intention is
[0:30] whether you want to fetch some data or
[0:32] add some data or update some data or
[0:34] delete some data and the role of routing
[0:35] is it expresses the where of a request
[0:40] where do you want to send your intention
[0:43] where or which resource you want to
[0:46] perform your action or your intent on
[0:48] you need to tell the server where do you
[0:51] want to go for example you have a
[0:52] request and the method is get right your
[0:56] intention is fetching or getting some
[0:59] data from the server
[1:00] and your route path or the URL path is
[1:05] slash
[1:07] users and the server sends you an array
[1:10] of
[1:12] users okay so what you're saying is I
[1:16] want to fetch some data you want to
[1:18] fetch some data your action is fetching
[1:21] and from where or what kind of data
[1:24] right this is the resource this is the
[1:27] route whatever you want to call it and
[1:31] the combination of these two your
[1:34] intention your action and your route the
[1:37] URL parameters the address the server
[1:41] takes this and this and Maps it to a
[1:43] particular Handler or a set of
[1:45] instructions and it performs all the
[1:47] business Logic the database operations
[1:50] and whatever is needed and returns you
[1:52] the data and to summarize it you can say
[1:55] that routing is basically mapping URL
[1:57] parameters to a server side logic and
[1:59] and that's all there is to it and here
[2:02] we have our familiar BB Suite interface
[2:05] and we have a react app which we will
[2:07] use to demonstrate some of these routing
[2:10] Concepts so I'll just go ahead and fire
[2:12] some apis and then we can jump in and do
[2:15] some analysis so the first request was a
[2:17] get request and if you look at the
[2:20] request and response this part we are
[2:23] already familiar with this is the HTTP
[2:25] method this is our intent or the action
[2:28] we want to perform which is get or
[2:31] patching now the this part this is what
[2:35] we call the route right the address of
[2:39] our request where do you want to go in
[2:41] the server which is in this case / API
[2:44] SL books books is called a resource and
[2:47] we'll learn more about resource when we
[2:49] study about rest API concepts for now we
[2:51] can just assume this is a route right
[2:54] and this is a route so this is our
[2:55] action this is the address you want to
[2:57] go to in the server and when we send
[3:00] this request and the request goes
[3:02] through the server responds with this
[3:04] data right whatever the responses it
[3:06] does not matter and for the sake of this
[3:09] demo we are just sending some fillers
[3:11] but typically this is what happens you
[3:13] send a request the server does some kind
[3:15] of authentication if it's there then it
[3:16] sends the data and then in the next
[3:19] request which is a post request here the
[3:21] intention is post the HTTP method is
[3:24] post the route is still the same/ API SL
[3:27] books the request goes through it
[3:29] creates another book or whatever the
[3:33] resources and it returns all the
[3:35] resources again in the response right so
[3:37] if you notice here in the previous
[3:40] request and in this request this route
[3:42] part is the same so what happened is in
[3:44] the previous request the request was a
[3:46] get method and the route was SL API SL
[3:52] books and in this request it's a post
[3:55] method right and the route is still the
[3:58] same/ API Das books so what happens in
[4:01] the server is these two things the
[4:03] method and the route these two things
[4:07] are kind of a key which map to a
[4:09] particular Handler in the server right
[4:11] the server first checks what the method
[4:13] is then it checks the route and it
[4:16] concatenates these two and forms a
[4:18] unique routing logic right this is a
[4:21] unique path and this is another unique
[4:23] path these two will never Clash right
[4:25] these methods they differentiate between
[4:27] the two routes and now that we know what
[4:29] what basic routing is we can jump into
[4:32] different types of routing right and the
[4:35] first two examples that we discussed
[4:37] the/ API SL books for get and post these
[4:40] kind of routing or routes are called
[4:43] Static routes right and why are they
[4:45] call static routes for obvious reasons
[4:47] because they don't have any variable
[4:49] parameters inside the route and what do
[4:51] I mean by variable for example this part
[4:54] SL aa/ books this will stay consistent
[4:57] this is a constant right we don't have
[4:59] to think about a dynamic parameter
[5:02] inside this route this is constant we
[5:04] are always going to use this string /
[5:06] API / books whenever we make the request
[5:09] nothing changes in that and it is always
[5:12] going to return this kind of response
[5:14] that's why it's called a static route
[5:16] it's a constant or it's a particular
[5:18] string which never changes and it always
[5:21] returns the same kind of data so in that
[5:23] case what is a dynamic route so let's
[5:25] fire these two requests now
[5:30] and if we look at the first one so here
[5:32] if you see the method is get and the
[5:35] route is/ API SL users sl12 3 and in
[5:38] this case this is supposed to express
[5:41] the ID of the user the application of
[5:43] this API endpoint is we can fetch
[5:45] details of a one particular user using
[5:47] the ID of the user inside the route
[5:50] parameter and when we make this request
[5:52] the server can extract this particular
[5:55] ID from the route path and it can do
[5:58] whatever operation it wants to do like
[6:00] fetching the user from the database and
[6:02] returning the details of the user in
[6:03] this case we just the server is just
[6:05] fetching the user ID and returning it in
[6:07] the response to express that it got the
[6:10] user ID from the route since in this
[6:11] video we are not going to get too much
[6:13] into the code and we just want to
[6:16] understand the concepts behind it but
[6:17] just to give you an idea this is what
[6:19] the the route matching part in the
[6:21] server looks like the server is
[6:22] basically saying let's say the Handler
[6:24] is called route or let's say it's
[6:27] called R right R do
[6:33] get and in the matching part it is
[6:35] saying it's a string slash API SL
[6:42] users slash colon
[6:49] ID this part matches the method in the
[6:52] server and this part this part matches
[6:55] the route so the server is saying if any
[6:57] request with the method get
[7:00] and with the route slash API SL users
[7:04] and in the next part any kind of string
[7:07] right this Fallen ID it basically means
[7:10] any kind of string that comes in this
[7:12] format routed to this Handler whatever
[7:14] Handler is waiting to respond to that
[7:17] kind of route right so the thing to
[7:18] remember is uh this convention you'll
[7:21] find in any kind of servers it does not
[7:22] matter it's Java or python or nodejs or
[7:26] goang rust it does not matter this just
[7:30] a convention find this is what I've seen
[7:32] the industrywide practices mostly colon
[7:34] which says it's a dynamic parameter that
[7:36] the user is going to send in place of ID
[7:38] the use of this is when the request
[7:40] comes in our case request was / API SL
[7:44] users and /1 23 the request got routed
[7:48] to this part it matched with the get
[7:51] right we we were sending a get request
[7:53] and in the next part it matched the
[7:55] first / API then the next one/ users and
[7:59] it's a string right it looks like a
[8:01] number but in route parameters or in
[8:04] route paths whatever uh number special
[8:07] characters everything is converted into
[8:09] a string so this thing this gets
[8:11] inserted into this slot this Dynamic
[8:15] parameter slot which we are calling as
[8:16] ID if you read it it's clearly readable
[8:19] right you can read it like you're saying
[8:22] patch me some data because it's get and
[8:25] where is that data that is in/ API SL
[8:29] user
[8:30] and whose data that is it is with of the
[8:32] user with ID 1 2 3 right it's clearly
[8:35] readable that's the whole idea of rest
[8:38] apis because it it it provides a human
[8:41] readable construct to routing this is
[8:44] called a dynamic route and the
[8:45] terminology that we use is this part is
[8:48] called a route parameter or path
[8:50] parameter that is something to remember
[8:51] we have like two different types of
[8:53] parameters that's a little confusing one
[8:55] is these kinds of parameters these kinds
[8:58] of dynamic parameters are called path
[9:00] parameters because they go right after
[9:02] the forward slash right it is part of
[9:05] the route that's why they are called
[9:06] path parameters or route parameters and
[9:09] the next one we have query param so for
[9:10] this we can just type out something
[9:13] let's
[9:14] say some value and let's hit this
[9:20] API and we if we look into this API this
[9:24] is what it looks like this is the method
[9:27] and this is the route right this whole
[9:29] part is the route basically the route
[9:32] is/ API SL
[9:37] search question mark
[9:40] query equals
[9:42] to sum plus
[9:46] value and now I realize this is more
[9:49] readable here than here but anyway we'll
[9:53] make do so this part we understand right
[9:55] this is the route / API SL search this
[9:57] is the address that we want to go into
[9:59] the
[9:59] this is the part that server uses to
[10:04] match including the method and this
[10:07] route this is the part the server uses
[10:08] to match it to some Handler and it
[10:11] performs the logic and returns some data
[10:13] which is not important the thing to
[10:15] focus here is the query part here the
[10:18] question mark and the key and the value
[10:21] this is called query parameter that's
[10:23] the terminology and next is the
[10:25] application why do we use it because in
[10:29] post requests or in put requests we have
[10:32] the body of the request right we get to
[10:35] use the body and we can use the body to
[10:37] send some kind of data send parameters
[10:40] that we want to attach into the request
[10:42] we have some kind of container to send
[10:45] some user defined values into the server
[10:47] but in case of get request in rest API
[10:50] get requests don't have a body you want
[10:52] to send some value in the get request so
[10:55] let's say you can say that we can send
[10:58] those values in the path parameters
[11:00] right but path parameters serve a
[11:04] particular purpose right they serve as a
[11:06] semantic expression right in the
[11:09] previous request that we saw we were
[11:10] saying SL API SL users SL1 23 and the
[11:16] semantic meaning here is we want to
[11:18] fetch the details of a user whose ID is
[11:21] 1 2 that is the semantic expression in
[11:23] the path parameter but if we want to say
[11:25] we want to call this API which is/ API /
[11:27] search and we want to say the search
[11:30] value is some random value uh that the
[11:32] user has typed into the input box how do
[11:34] you want to send it let's suppose we
[11:37] want to send it in the path parameter
[11:39] what will it look like SL API SL search
[11:41] and Slash the value in this case it will
[11:44] be some
[11:46] value some value technically technically
[11:51] it's possible you can do this but it's
[11:54] it's very hard to maintain and it it it
[11:56] defeats the whole purpose of rest API
[11:58] right providing semantic Expressions to
[12:00] AP end points it defeats the whole
[12:02] purpose that's why we have this concept
[12:05] called query parameters in query
[12:07] parameters we can send a set of key
[12:10] value pairs in a request typically we
[12:13] use it with get request because we don't
[12:14] have a body to send data in so in get
[12:16] request we get these thing called query
[12:19] parameters which are key value pairs
[12:22] that we can send to the server to let to
[12:26] send some kind of metadata about the
[12:28] request for example let's say it's a
[12:31] request about fetching paginated data
[12:34] you want to petch a list of books which
[12:36] are paginated we have not gotten into
[12:39] pagination yet but I'm pretty sure you
[12:41] must have encountered it at some point
[12:43] they basically look like this so let's
[12:46] say it's a endpoint which fetches a list
[12:50] of books in paged format so it looks
[12:53] something like this SL API SL books and
[12:58] when you hit it the server returns an
[13:01] object or a Json and inside data you
[13:06] have whatever the a list of an array of
[13:10] books and it returns some a set of
[13:13] metadata about the response right and it
[13:17] looks something like this like
[13:21] total current
[13:23] page and total
[13:26] Pages things like this it depends on the
[13:29] implementation but something like this
[13:31] so the purpose of this is and you also
[13:34] have a limit here purpose of this is the
[13:38] server will paginate the data the
[13:40] response and it will send a chunk of
[13:43] data let's say the limit is 20 there's
[13:45] some kind of default limit so what the
[13:48] server will do is it will send 20 books
[13:50] from the start and it will let you know
[13:53] how many books are there in total let's
[13:55] say 100 books and what is the current
[13:57] page which is the page one and what are
[13:59] the total pages and if you divide 100 by
[14:01] 20 it will be like five pages right
[14:04] these are all the kinds of values you'll
[14:06] receive from the server and the client
[14:07] can use these parameters use this
[14:10] response metadata to make the subsequent
[14:13] requests accordingly according to the
[14:15] client's needs how how can it fetch the
[14:17] next page in the next page it can do/
[14:20] API SL books and in the query parameter
[14:24] it can do page equals to two right
[14:28] because by default the server send the
[14:30] page one we did not have to send any
[14:32] request any query parameter for the
[14:34] value of page or limit but in the second
[14:36] request we want do we want to tell the
[14:38] server that we want the response for
[14:40] page two so in a get request we can send
[14:42] that information using query parameters
[14:44] this is one application usually API send
[14:46] different kinds of parameters in the
[14:47] query for example you want to filter by
[14:50] some user defin parameter you want to
[14:52] sort it what is the order you want to
[14:54] sort in whether it is ascending or
[14:56] descending all these kinds of
[14:57] information will go inside query
[14:59] parameters in in the form of key value
[15:01] so that is basically the uses and the
[15:05] definition of quy parameters and this is
[15:07] what the API typically looks like next
[15:09] we have is nested route this is not
[15:12] really a type of routing it's just a
[15:15] practice that you will see everywhere
[15:17] because in rest apis for a semantic
[15:20] expression we often have to resort to
[15:23] nesting right nesting different types of
[15:24] resources and the nested route is
[15:26] typically the result of that and if we
[15:29] hit this API and want to see what it
[15:31] looks like this is what the request and
[15:33] response looks like so what it says is
[15:36] is is the get request and this is the
[15:39] route uh we can say this is the static
[15:41] part of the route and this is one
[15:43] Dynamic route parameter or path
[15:45] parameter and this is the second Dynamic
[15:47] path parameter and the application of
[15:49] this is and why do we do this because
[15:53] again to express the semantic meaning so
[15:55] what we are saying here is we want to do
[15:57] a get operation
[15:59] on
[16:01] this route right let's say/ API /
[16:06] users with the user whose ID is 1 2 3
[16:10] you want to fetch the details of this
[16:12] user so semantically the first part
[16:15] expresses that we are fetching
[16:17] information or data which is related to
[16:19] this user and the second part says we
[16:21] are again fetching the posts of that
[16:24] user and to go one level deep again you
[16:28] are fetching a a particular post which
[16:30] is the post with ID 456 we can stop at
[16:33] different phases here okay let's see so
[16:35] the first part the static part is/ API
[16:38] SL users this is a static part and this
[16:42] in itself is one route which we saw
[16:45] earlier it it it returns a result right
[16:48] if you do/ API SL users it will return
[16:52] list of all users because that's the
[16:53] Handler of that match is doing right if
[16:57] we go one level deep again/ API SL users
[17:02] SL1 23 and this is a unique route in
[17:06] itself because we added a dynamic
[17:08] parameter and in the server s side it
[17:10] will see the get method and it will
[17:12] match with a different Handler right and
[17:14] that Handler will return the information
[17:17] of this user whose ID is 1 12 3 so this
[17:21] is one level of nesting we can go
[17:25] further which is/ API SL users SL SL1 23
[17:30] and/
[17:32] posts and now at this point what the Ser
[17:35] will seees it's a get method and we are
[17:38] it will match with a Handler which
[17:42] returns all posts of a particular user
[17:45] because we stopped here right and this
[17:48] expresses a different meaning
[17:50] altogether we are fetching the posts of
[17:54] a user with ID 1 2 3 all the users posts
[17:57] right and and in this demo what we are
[18:00] doing is SL API SL users SL1 23 SL posts
[18:09] SL
[18:11] 456 and what this is saying we want to
[18:15] fetch data of user with ID 1
[18:19] 123 what do we want to fetch we want to
[18:21] fetch the posts and not all post we want
[18:24] to fetch a particular post with the ID
[18:27] 456 so for obvious reasons this is
[18:30] called a nested route right because we
[18:32] Nest different types of information in
[18:35] different levels to express different
[18:38] semantic meanings and it results in
[18:41] different kinds of responses all right
[18:43] that's all there is to it in nested
[18:45] routing it's pretty convenient and you
[18:47] will see it getting used pretty much
[18:50] everywhere if the API is even has a
[18:52] medium level of complexity next up we
[18:54] have an interesting concept called route
[18:56] versioning and deprecation so let's just
[18:59] fire these two apis and we'll jump into
[19:01] the concept of
[19:03] that okay so if you look into
[19:07] this so this looks pretty much like our
[19:11] earlier request except it has this
[19:13] keyword which is V1 it it says API slv1
[19:18] SL products and if you look at the
[19:21] second request it says V2 right so this
[19:26] is called route versioning it is a very
[19:29] common practice in API endpoints uh
[19:32] servers which has a rest API uh
[19:35] interface and the the use of this is if
[19:40] we look at these two requests and
[19:41] responses for that we'll understand why
[19:44] do we use versioning in servers right in
[19:47] API endpoints if you look at the
[19:49] response of this we are saying / API
[19:53] slv1 products and this is what the
[19:55] response looks like it has field data
[19:58] and and it has an array and each array
[20:01] has an object Json with ID name price ID
[20:06] name price right and in the second
[20:09] request which is the V2 request we have
[20:12] again data and we have ID title price
[20:15] right in the first one we had ID name
[20:18] price in the second one we have ID title
[20:20] price and now it is a pretty trivial
[20:23] example usually the use of versioning is
[20:25] let's say you have an API endpoint and
[20:27] you are returning data in a particular
[20:29] format right and later on new
[20:32] requirements came in let's say you were
[20:34] earlier serving a web app and future in
[20:37] the future you are serving a react
[20:39] native app right an Android app or a
[20:41] flutter app for that entity or that
[20:42] device you had to change the response of
[20:44] your data so your first option is
[20:47] changing the whole route right changing
[20:49] the whole route matching part so let's
[20:51] say you can say/ API SL new products
[20:54] right or what you can do is you can add
[20:57] that to your versioning you can say in
[21:00] the version one of our API we were
[21:02] serving responses in this format and new
[21:04] requirements came in and in version two
[21:06] we are serving in this format one thing
[21:09] it expresses your intention very clearly
[21:11] you have the version one of response
[21:13] your version one of response and you
[21:15] have version 2f response the second part
[21:18] is you did not have to change your whole
[21:20] route you did not have to do/ API SL new
[21:24] products using this versioning concept
[21:27] you can even eventually deprecate V1 you
[21:30] can let's say uh send a notice to your
[21:33] front end Engineers that after the V2 is
[21:35] released V1 is deprecated so in the next
[21:39] release all the engineers can eventually
[21:42] migrate to V2 so they have this window a
[21:45] particular window where they have the
[21:47] opportunity to migrate the request
[21:50] endpoints to the V2 format and
[21:53] eventually you will completely get rid
[21:54] of V1 and you'll make the V2 to V1 right
[21:57] so you have a very stable and complete
[22:01] workflow to add new structure to your
[22:04] API endpoints add breaking changes to
[22:06] your API endpoints using this workflow
[22:09] and your engineers your client have
[22:12] window where they have the opportunity
[22:14] to migrate into the new structure that's
[22:16] the use of route versioning and
[22:18] deprecation in the end we have something
[22:21] called catch all route so if we hit
[22:26] this and if we look at the request and
[22:28] in
[22:29] response so we what we are doing here is
[22:33] we are sending requests to a route which
[22:36] the server does not serve for right we
[22:39] are doing SL a/ V3 SL products at this
[22:42] point the server does not serve
[22:44] responses for this route right it does
[22:46] not have an Handler it does not cater to
[22:48] requests coming into this endpoint so
[22:51] typically what the server will do is in
[22:53] the end after serving all the different
[22:55] routes and all the methods uh associated
[22:58] with those route in the end it will do
[23:00] is slash
[23:02] star whatever request after going
[23:05] through all the previous route matching
[23:07] algorithms whatever request reaches here
[23:10] this part it will be mapped to a Handler
[23:13] and that Handler will send a
[23:15] userfriendly message that this route
[23:19] which you are requesting this route does
[23:21] not exist right this route are not found
[23:23] so instead of just sending a null
[23:26] response which is the default Behavior
[23:28] if you don't do a catch all handling we
[23:31] are just sending a userfriendly message
[23:33] to let the client know that we don't
[23:35] cater to this endpoint that's all catch
[23:37] all route is about and with that we have
[23:39] covered pretty much all the concepts
[23:41] that one needs to know before diving
[23:44] deep into different kinds of routing and
[23:47] all the components of routing like query
[23:49] parameters path parameters and all the
[23:52] nested Dynamic parameters and that's all
[23:55] pretty much you need to know to get into
[23:57] a backend code base and and understand
[23:59] the routing parts and make changes to it
[24:01] and add new things
