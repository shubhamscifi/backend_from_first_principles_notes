# Transcript — "3. What is a Backend, how do they work and why do we need them?"

Source: YouTube auto-captions (json3), fetched via yt-dlp. Timestamps are `[m:ss]` and mark the start of each caption chunk (not exact word boundaries).

**ASR quirks corrected by cross-referencing on-screen captures** (the notes use the corrected form; the raw lines below keep the original ASR text):
- "Senus doxyz" / "Senous doxyz" → the real domain shown on screen is **sriniously.xyz** (Namecheap DNS panel, nginx `server_name`, browser tabs all confirm the spelling).
- "enginex" / "engx" → **nginx**.
- "sbot" → **Certbot** (visible in the nginx config comments: `# managed by Certbot`).
- "pn2" → **PM2** (confirmed by the `pm2 list` terminal output).
- "course" / "cor headers" / "corse policy" → **CORS** / "CORS headers" / "CORS policy".
- "data server" (when discussing overload) → contextually means the **database server**.
- "a instance" / "in a s" → **an EC2 instance** / **in AWS**.
- "prent code" → unclear ASR garble, likely "the front-end code" or "present code" of a website; left as paraphrase in the notes rather than quoted.
- A few other filler/garbled words are paraphrased rather than quoted verbatim in NOTES.md, per transcription-quality caveats below.

---

[0:00] let's picture it back end in its
[0:01] traditional definition is a computer
[0:03] which is listening for HTTP or websocket
[0:06] or grpc or any other kind of request
[0:09] through an open port whether it is 0 or
[0:12] 443 which is accessible over the
[0:16] Internet so that clients or other front
[0:19] ends can connect to it send data to it
[0:22] or receive data depending on the kind of
[0:24] request and we call it server because it
[0:27] provides or it serves some kind of
[0:30] content whether it is static files like
[0:32] images or JavaScript files or HTML files
[0:35] or it could be
[0:38] Json and it also accepts data if this
[0:41] client sends something now that is a
[0:43] fair definition of what a back end is
[0:46] and how it works but I want you to get a
[0:49] holistic view to actually see the
[0:51] components physically how they work
[0:53] behind the scenes so let's go through
[0:55] this whole flow now I have a backend
[0:57] server which is deployed in AWS so let's
[1:00] take that as an
[1:02] example
[1:08] demo
[1:13] users and this is some sample data the
[1:16] back end is serving so let's do it one
[1:18] more time and this time open the network
[1:21] toolbar and if we refresh one more time
[1:24] let's disable cache so that we get the
[1:26] appropriate status code all right so
[1:28] this is the request which starts from a
[1:31] browser and reaches our server and we
[1:34] receive this response now we will cover
[1:36] request and response in a later video
[1:38] for now let's look at how the whole flow
[1:40] looks like so let's trace it out let's
[1:43] Trace how our request starts from our
[1:45] browser and reaches our server so the
[1:47] first thing that you can see is the
[1:49] domain name so if you can see it this is
[1:52] the domain name Senus doxyz and this is
[1:56] a subdomain so the first thing that
[1:58] comes to mind is we should take look at
[2:00] our DNS server now this is my DNS server
[2:03] and this part is the important part
[2:06] where we have defined different types of
[2:07] Records now DNS itself is a huge topic
[2:10] so instead of going too deep into that
[2:13] I'll just give the basics here now to
[2:15] oversimplify it DNS has different types
[2:17] of Records you can use a records to
[2:19] point to a particular IP and you can use
[2:22] C Name Records to point to a particular
[2:24] domain name or subdomain right so along
[2:27] with my other existing domains and
[2:30] subdomains the thing to focus here is
[2:32] this part now if you see here we have
[2:34] two a records and one of them is backend
[2:36] demo and it is pointing to a particular
[2:39] IP address and where is this IP address
[2:41] coming from so this IP address is of an
[2:43] E2 instance which is in a s now this is
[2:46] my AWS console let's go to
[2:51] ec2 and then let's go to
[2:54] instances and this is the deployed
[2:56] instance now if you see here this is the
[2:58] public IP address that that we just saw
[3:00] in our DNS config so that particular
[3:03] subdomain which is backend demo points
[3:05] to this IP address and our request
[3:07] reaches here to our ec2 instance through
[3:09] this IP and before it reaches our server
[3:14] or the particular computer it goes
[3:16] through a firewall which is the AWS
[3:18] native firewall the firewall has to
[3:20] allow some kind of request to go through
[3:22] now if you look here this is the
[3:25] security group that is assigned to our
[3:27] AWS instance uh which basically means
[3:29] that using this we can specify what are
[3:32] the ports we want to allow uh what are
[3:35] the ports that we want to be accessible
[3:38] over the internet right so you can see
[3:40] we have allowed three different kinds of
[3:42] ports and we use this port to log into
[3:44] our AWS instance to terminals or command
[3:47] front so that we can do different kinds
[3:49] of operations and the https and HTTP
[3:52] ports now this is the important part our
[3:54] request goes to the domain server which
[3:56] points to our AWS instance IP and
[3:58] through the IP it reaches the instance
[4:00] and before going into the computer it
[4:02] passes through these firewalls so if we
[4:04] don't allow these two ports like 443 for
[4:08] allowing https traffic or 802 allow HTTP
[4:11] traffic if you don't allow it the AWS
[4:13] will block it right here and our request
[4:15] won't be able to reach our server so
[4:17] this is an important part and finally
[4:19] after this our request reaches to our
[4:21] computer now after our request reaches
[4:23] here into our a instance we are using
[4:27] something called a reverse proxy which
[4:30] basically means it is a server which
[4:33] sits in front of other servers so that
[4:36] we can manage different types of
[4:38] redirects or configs from a centralized
[4:40] space instead of changing the configs in
[4:42] every single server so for that we are
[4:44] using enginex and this is how our config
[4:46] looks like there are a lot of stuff here
[4:49] but the parts to focus here is we're
[4:51] using something called sbot to assign
[4:53] SSL certificates automatically but not
[4:55] something to worry about in this demo
[4:57] the parts to focus here is it is
[4:59] listening for Port 80 in our AWS
[5:02] instance and it is
[5:05] redirecting that request to Port 443 so
[5:08] which is an https request so that part
[5:11] is managed by sbot and the part that we
[5:13] have configured is this so what we're
[5:16] saying is this is my domain name so we
[5:19] can Define it using the field server
[5:21] name this is our subdomain back in demo
[5:24] and whatever request that comes to this
[5:27] domain so which is already routed by DNS
[5:30] server so it will reach this instance so
[5:32] that is not something you have to worry
[5:34] about and what we are saying is whatever
[5:37] request that comes to this domain our
[5:39] engx config will redirect those requests
[5:41] to our Local Host 3001 which is the port
[5:44] our server is running on our node server
[5:46] is running on and this is the final
[5:48] redirection so if we take a look at our
[5:51] processes Let's Do
[5:55] pn2 List we are using pn2 to manage our
[5:58] processes
[6:00] so we can see here that we have two
[6:02] processor running one for front end and
[6:05] another for back end and this is a node
[6:08] server so this is the final hop and if
[6:11] you want we can also check this if you
[6:13] just do call Local
[6:16] Host 2001 SL
[6:19] users and we will get the same response
[6:22] so from the point of view of this
[6:24] instance our server our node server is
[6:27] running in Local Host and we using
[6:29] engine and domain names to Route
[6:31] requests to our local server over the
[6:33] Internet so if we were to summarize our
[6:36] request starts here in the browser it
[6:38] goes to our DNS server then that goes to
[6:42] our AWS servers and it goes through a
[6:46] firewall and that reaches our AWS
[6:50] instance right and that request is then
[6:54] reaches
[6:55] ngx and that finally forwards that
[6:58] request to our
[7:00] Local Host 3001 our final server so it
[7:04] goes through all these hops until it
[7:06] finally reaches our server so when we're
[7:09] developing in our Local Host you can
[7:11] just open your browser and go to Local
[7:13] Host 3000 / users and you'll see the
[7:15] same response and we saw that in our AWS
[7:18] instance also if you call to our server
[7:21] we get the same response now you should
[7:23] have a fair idea of how a request looks
[7:26] like and how a request travels over the
[7:28] internet and reaches server but why
[7:31] exactly do we need these backends I'll
[7:34] give an example imagine you're scrolling
[7:37] through your Instagram feed and you come
[7:40] across your friends posts as usually you
[7:43] like them you click on the like button
[7:45] and on the other side your friend gets a
[7:47] notification that you like their post so
[7:49] between you clicking on the like button
[7:51] and your friend getting the notification
[7:53] what exactly happened now that is where
[7:55] the concept of backend comes into play
[7:57] you click on the like button the app
[7:59] send a request to the server the server
[8:01] passes that request and sees who is the
[8:03] user and it finds your name or your ID
[8:06] or whatever and then it persists and
[8:10] save that the data the action of you
[8:13] liking it it has the server has to save
[8:15] it in some kind of way usually in a
[8:17] database it saves that information and
[8:21] then it checks who is the user the user
[8:23] who's post you like and it finds that
[8:25] user's ID and it sends a notification it
[8:28] triggers some kind of action that sends
[8:30] a notification to that user and the user
[8:33] gets a notification in their phone so
[8:35] all these interaction that happened
[8:37] between you clicking on the like button
[8:38] and your friend receiving the
[8:39] notification there has to be some kind
[8:42] of server a centralized computer that
[8:45] has to have all kinds of information
[8:47] about all the users because if you look
[8:49] at your app it is designed it is
[8:51] customized according to your needs and
[8:54] your profile and all the people you
[8:56] follow right and all the actions that
[8:59] you can perform on your account
[9:01] similarly that is the case for your
[9:03] friend they only receive the
[9:04] notification that is intended for them
[9:07] but a server has to have all kinds of
[9:10] information right all kinds of
[9:12] information of all kinds of state so it
[9:15] has to be centralized and from whatever
[9:17] we have seen till now if you try to
[9:21] condense down and if you try to strip it
[9:23] down the responsibility and the use of
[9:25] backend to a single word it will be this
[9:30] data right the need to fetch data the
[9:33] need to receive data and the need to
[9:34] persist data somewhere and any kind of
[9:37] actions and every kind of action that
[9:39] deals with data and if you ask me why
[9:42] not just do everything on the front end
[9:45] right since that is also some kind of
[9:48] device or some kind of computer
[9:49] depending on what you are using so why
[9:52] not do it here why not connect to the
[9:54] database here and why not do every kind
[9:56] of actions that servers do and since
[9:58] everything is distributed everywhere
[10:00] we'll have better performance right
[10:02] technically and that is an excellent
[10:05] question so in order to understand that
[10:07] why can't we use all those
[10:09] functionalities in front end we have to
[10:11] see how front ends actually work behind
[10:13] the scenes now like our earlier backend
[10:15] demo let's do a demo for how front end
[10:18] works from end to end this is a nextjs
[10:20] application that I have deployed in the
[10:22] same aws2 instance open the network
[10:24] toolbar again and let's hit the refresh
[10:32] and what we see here is the first
[10:34] document that the browser fetches we
[10:37] look at this it calls this domain name
[10:40] and if you look at the response it is an
[10:43] HTML file the browser fetches the HTML
[10:45] file and all the resources for example
[10:47] all these JavaScript and all the images
[10:51] the fonts and the CSS files all of those
[10:54] different things are fetched in
[10:55] different different requests after we
[10:57] have our primary HTML file and in our
[10:59] record we see that we have an entry for
[11:02] this subdomain which is front end demo
[11:04] and it points to this particular IP
[11:06] address and if you trace that we land
[11:08] here which is the a E2 instance and we
[11:10] can see that this is the same public IP
[11:12] address next as usual the port 443 and
[11:14] the port 80 has to be allowed for https
[11:17] and HTTP traffic to get through to our
[11:19] server and finally the request land here
[11:21] our ec2 instance and if you look at the
[11:24] engine config this is what it looks like
[11:27] again most of the things are the same
[11:29] same as it was in our backend server we
[11:31] have the same Serb configs but the thing
[11:34] that is different is here we are
[11:37] listening for this domain which is the
[11:39] front end demo and whatever traffic that
[11:41] comes to here we are redirected to the
[11:43] Local Host 3000 instead of redirecting
[11:46] to 3001 we are redirecting to Port 3000
[11:49] and finally the request reaches our
[11:50] frontend nextjs server which serves the
[11:53] files which is the JS file the CSS file
[11:56] and the HTML file which are sent over
[11:58] the network to our browser and after
[12:00] going through all of that after we
[12:01] receive our main HTML file what the
[12:04] browser does is it goes through all
[12:05] these resources the JavaScript files the
[12:08] CSS files and the fonts and it fetches
[12:10] them one by one once it fetches all the
[12:12] CSS which you can see here it paints our
[12:15] window that's how we get all these
[12:17] Styles the background black and these
[12:19] fonts and these button Styles and once
[12:21] the browser fetches all the JavaScript
[12:23] files that's when it hydrates all the
[12:25] event listeners for buttons and all any
[12:27] kind of interactions that we have in
[12:29] this page for example if you click on
[12:31] this button this is what it happens it
[12:33] redirects to another page that happened
[12:35] because the browser fetched all the
[12:36] JavaScript added all the event listeners
[12:38] and that's how the button started
[12:39] working so what do we notice here
[12:42] whatever front end logic that you have
[12:44] written whatever the JavaScript that you
[12:47] have written is all fetched by the
[12:50] browser from our server and it is
[12:53] executed by the browser in our machine
[12:56] in client's machines right so the
[12:59] browser is our runtime compared to our
[13:03] traditional backends which we saw
[13:05] earlier the one in AWS ec2 instance
[13:08] where we sent a request the server
[13:11] processed the request and sent us the
[13:13] result so the actual processing happened
[13:15] on the server right and it is exactly
[13:18] the opposite for front end where it
[13:20] sends us the code but the browser runs
[13:23] the code whatever logic that is run it
[13:25] is run by the browser so that is a key
[13:27] difference to notice here now there are
[13:29] a couple of issues that we find here
[13:32] right because browser run times are
[13:35] often sandbox environments which means
[13:38] they are isolated from our operating
[13:40] systems the processes and the file
[13:43] system everything is an isolated
[13:45] environment which means the code can
[13:47] only access limited amount of resources
[13:49] for example the Dom which is the
[13:52] document object and browser apis for
[13:55] example local storage or cookies and
[13:57] external apis but only if the external
[14:01] API has the all the required amount of
[14:04] headers we have not covered course yet
[14:06] which we will in a future video in much
[14:08] more depth but you can imagine course as
[14:11] a policy a security policy of browsers
[14:14] which restricts JavaScript code to call
[14:17] external apis which is not the same as
[14:19] the current domain for example we have
[14:21] this frontend app in this domain which
[14:23] is frontend demo
[14:24] doxyz so we can only call resources or
[14:29] can only fetch resources and call
[14:31] external apis which are in the same
[14:34] domain if we try to call a different
[14:37] domain then the browser will block the
[14:39] request because of course policy and
[14:41] there are ways to get around that which
[14:43] are through HTTP headers which we will
[14:45] explore later and if you think about it
[14:48] all these sandboxing and security
[14:50] restrictions make sense because
[14:52] essentially what a browser is doing is
[14:55] it is fetching code from a remote server
[14:57] and executing it in the the users
[15:00] browser and if it's not careful enough
[15:03] or isolated enough the remote code can
[15:05] easily access data or files from users's
[15:08] computer which is not a good thing for
[15:10] example imagine you go to a website and
[15:12] you have no idea what is the prent code
[15:15] of that website and if browsers did not
[15:17] isolate environments that code can
[15:20] easily get access to your file system
[15:22] copy all your files your sensitive
[15:23] details and send it to their servers
[15:26] right so that is a very scary idea
[15:28] that's why browsers have all these
[15:30] security policies now coming back to our
[15:32] original question why can't we write
[15:34] backend logic in front end so the first
[15:37] thing obviously is security
[15:40] reasons security
[15:43] reasons because the security policies of
[15:46] browsers are so restrictive and often
[15:48] times a back needs to access underlying
[15:50] file system whether it's to write to a
[15:52] log file or access environment variables
[15:56] and browsers won't allow that that is a
[15:58] huge restrict
[15:59] for a backend server the second thing is
[16:02] you cannot call external apis whenever
[16:05] you want unless that API has all the
[16:08] appropriate cor headers and since we
[16:10] don't have control over all the external
[16:13] apis this is also a big deal breaker
[16:15] because backend servers often need to
[16:18] connect to other servers and fetch data
[16:21] from multiple places so we cannot have
[16:23] this restriction now the third thing is
[16:26] databases
[16:30] now the server runtime has access to all
[16:32] Native database drivers for example PG
[16:35] for postgis and mongodb and that allows
[16:38] it to communicate efficiently with
[16:40] databases these drivers are written to
[16:42] work in environments that can handle
[16:44] socket connections handle binary data
[16:46] and maintain persistent connections
[16:48] things that browsers cannot do and we
[16:50] will explore later how backend servers
[16:52] communicated with databases but to
[16:54] simplify it backend servers maintain a
[16:57] list of connection
[16:59] uh which is often called a connection
[17:00] pool to our database server so that it
[17:04] does not have to create and Destroy
[17:06] connections again and again because
[17:09] backend servers receive thousands and
[17:11] thousands of requests in seconds and if
[17:14] they do the connecting and destroying
[17:16] logic with each request the data server
[17:18] is going to get overwhelmed and it
[17:20] cannot handle that load so drivers are
[17:24] written in a way that can maintain a
[17:27] list of connections and browsers are not
[17:29] designed to maintain persistent
[17:31] connections to databases and even if
[17:33] they were each user would need to open
[17:35] their own delete connection to the
[17:37] database overwhelming the database
[17:38] server with too many connections there
[17:40] is also no easy way to manage connection
[17:42] pooling or efficient query execution
[17:44] from the browser environments now the
[17:46] last thing
[17:48] is computing
[17:51] power front end
[17:53] applications as we use them are
[17:55] everywhere it could be a smartphone it
[17:58] could be be a desktop it could be a
[18:00] laptop and any kind of environments that
[18:03] we can imagine even a computer which has
[18:05] a 256 mbf RAM and with a single core
[18:08] processor and the user might not have
[18:10] enough computing power to perform some
[18:12] heavy business logic and things will
[18:15] start to lag and sometimes break because
[18:17] of the load so for that reason if it's a
[18:20] centralized backend server which serves
[18:23] and CS to a large number of clients we
[18:26] can easily increase its memory and and
[18:28] CPU whenever we want and we can easily
[18:31] deal with the load we can continue this
[18:33] list as long as we want but this should
[18:36] give you a fair idea that keeping
[18:38] backend logic in front end is not a good
[18:40] idea uh that is assuming if we can do it
[18:43] in the first place great now we have
[18:45] seen what a backend is why do we need it
[18:48] and how does it work on a very high
[18:50] level now this is a very good place to
[18:52] be in before we start our journey of
[18:54] learning backend engineering now let's
[18:56] explore what are these principles and
[18:58] why we should learn in this particular
[18:59] way
