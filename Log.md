## Entries are in reverse chronological order

### [Jump to end](https://github.com/carlinmack/afp/wiki/Log#20200915---second-teams-call)

### 2022.03.11

At the beginning of the meeting today I summarised how the evaluations went. Besides from one notable crash, they went well. The feedback was valuable and people felt that the added features were justified and useful. I have so far performed the evaluation with Jake, Imogen and Richard and I will do it with Mark on Monday. I have written up the results from the first three already in the report.

We then spoke about the report, and I've hit 20 pages of text. I'm consistently writing each day, and I've done the traffic light colouring for the headings. Jacques suggested that I get a fairly final draft ready for the 28th, which I should be on track to do.

In terms of implementation, there are a couple things like Topics and Statistics to do, as well as one small thing for Fabian. Once I've done the thing for him, I will ask him if I could get some general AFP statistics for context in my report.

Finally, we spoke about potentially submitting a paper to a conference. I would have time to do this in summer, and we looked at https://cicm-conference.org/2022/ which has an abstract submission in May. Finally, we discussed the project I'll be working on in Summer which is https://scholia.toolforge.org/ Me and James might meet some time to discuss Wiki things like DBPedia and others.

### 2022.03.04

In our meeting today, I started by demonstrating the notifications system I re-implemented over flexible learning week. I explained that I am building on top of Isso, and querying its tables. I've also added live updating of the notification indicator and made scaling considerations. Specifically, if you have made a comment on page load it will request if there are any unread comments. Every second after this it will request what the most recent comment id is and if there is a new comment it will request whether there are now any unread notifications.

We then looked at the sign up and account creation pages. Jacques contested the non-obligatory but implied-required fields and James suggested that I add informational messages to explain what is expected. After the evaluation I will add both as I want to keep things static for now.

I then showed Jacques and James that we will be attributed when the AFP is integrated which is great news! :D I will update James and my affiliations.

We then briefly touched on the report and Jacques would like me to start using the traffic light system and change bars when I improve something based upon feedback.

In terms of final implementation work, I have a couple things still to implement like topic pinning and improving the statistics. Jacques suggested I create some dummy data so that screenshots included in the report are more realistic and I will ensure to do this.

### 2022.02.13

In the meeting on Friday, I started by talking about designing the new evaluation. As I am basing this evaluation on the previous one, I am going to have them use the new interface. This means that I will either need to host it somewhere or design the evaluation to be done in person. I have emailed the ITO to see if it's possible to host it on DICE, otherwise I will think about the changes I need to make to have it in person. I am planning on running it with the same four individuals as last year, and I will ask them about their availability at the beginning of March.

In terms of writing, there is a new template that we are to use which includes an ethics declaration. I have not familiarised myself with the ethics policy so I'm not sure if we would need to have the evaluation cleared with the ethics board (probably not). I will do this research and report back.

I also thought about some other avenues of user engagement I could go down. While RSS is not popular anymore, it would be a way that people could use to keep up with the AFP. Jacques suggested that I see if I could perhaps create a mailing list on top of RSS and I'll look into how this could work. I also thought about personalisation. This is difficult on an Archive, but perhaps people could pin topics that they are interested in so that they are more visible, and these could be displayed on their profile so others could see research similarities. Finally, I think improving accessibility would allow more people to engage with the AFP, but unfortunately it is overlooked and not very flashy.

Finally, I will do more development for features for the evaluation this week and of course writing.

### 2022.02.04

In the meeting today with James, I started by demonstrating the behaviour of the new graphs on author pages to show views and downloads. As described in the previous update, they only show when there are three or more entries, and the labels are dropped when there are more than eight. This is so that the graphs can be displayed in a small amount of space. I'm continuing to use the same library as used for the current statistics page as it is still appropriate for the use case. As this is not sensitive information, the graphs are visible to all.

I then spoke about the Kano Analysis technique I learned about. Basically, this is a nice way to define priorities and would've been useful to think about at the start of the project. In this project I think it will be mostly useful for the write up.

In terms of next steps, I'm going to design the evaluation and again start writing. In terms of the evaluation, I'm thinking of doing something very similar to last year with more emphasis on the open-ended questions. This will make the two projects comparable, but also give more insight as this part is not just a simple redesign. I intend to run this evaluation early March as this will be after the strike action. In designing the evaluation, I will also scope out the final things which I will implement in the coming weeks.

### 2022.01.31
In my meeting with Fabian today he first showed me how to allow local development by turning off CORS. This is only needed for development, as in production it will all be on the same origin. He then showed me how the theory browser works in more detail. We then discussed how the sidekick could be improved, particularly in avoiding breaking identifiers over several lines. I volunteered to do this as I have an idea for this and I'm more experienced with styling than Fabian.

We then looked at other outstanding work on the AFP which is mainly setting up the devel.isa-afp.org functionality. I highlighted that it would be nice to make updating the Isabelle version nicer as it occasionally needs to be updated.

I had thought that Fabian had implemented a dark mode on the AFP, but it was just a browser extension that flipped the colours. Fabian felt that a dark mode would be nice but not that important for the site.

Finally, Fabian has spoken with Gerwin and he was happy with the work and that generally the people of the AFP think it is modern and a great improvement :)

### 2022.01.27
In our meeting with Fabian, he started by introducing us to the changes he has made since our last meeting. Primarily he has worked on the new theory browser which allows users to dynamically load theories of interest, rather than all at once. The sidekick panel has also been expanded allow users to browse by facts, constants, lemmas, etc. Additionally, scrolling in the main window also scrolls the sidekick panel so that it stays relevant. Finally, he has moved away from the relatedEntries.py approach and is instead using the Hugo related content feature.

Fabian then asked how the mobile view was going and I told him that I had implemented most of it and checked it into his repository the day previous. I directed people to visit afp.theoremproving.org where they could use the Responsive Design Mode to view the design. I noted that this would have to be slightly changed to work with the new theories browser, and Fabian commented that it might need to be rethought on mobile — perhaps only showing one theorem at a time.

Jacques then asked about timeline and Fabian suggested perhaps a couple months before it is ready. First he must present it to the stakeholders in the AFP and get their feedback first.

At the end of the meeting Fabian and I agreed to meet at 1300 CET or 1200 GMT on Monday to discuss the technical details of future work.

### 2022.01.22

In the meeting on Friday, I started by introducing the work I did over the winter break. I described how previously you could only view your account, but now I have added the ability to view accounts when not logged in. Additionally, I have added notifications, error messages and improved information on user profiles. It turns out that a lot of implementation work is on unglamourous things such as form handling, ensuring that input is sanitised etc. Jacques commented that while this is necessary, it is important to have enough flashy features that I can talk about in my report.

We then had a conversation about the sign up page, which asks for a username, email, and password. We want this to be as simple as possible so that signing up is as easy as possible. The unfortunate thing is that with this set up I can't mandate that people set a username on a separate page or later. Additionally, if they do not set a username then that would break the system as you couldn't access their profile. We discussed instead having a unique ID per user that is set on the server side or describing what this string is for. This conversation highlights the need for noting down these decisions so that they can be justified later.

This led into a conversation about the evaluation section in the report, specifically reflecting on the difficulties of this approach. Jacques thought that this was a good idea and could be a section in the implementation or in the evaluation, or even a chapter if there is enough detail.

In terms of next steps, there are a bunch of details that need to be added to complete the features I've started, such as being able to create notifications. Also, I need to add the ability for author profiles and for claiming entries. This will also require email verification. I will need to consider what I can add in terms of flashier features. Finally, outside of implementation I need to prepare a presentation and design an appropriate evaluation for February.

Finally, we discussed meeting with Fabian and we decided to meet on Thursday 12:15pm and to get a rough agenda before the meeting so that we can have a productive meeting. At this point I mentioned that Fabian probably wants me to do the mobile design, which I think could tie into my current project as it is completely new for this project. Jacques was persuaded but emphasised that I need to approach it carefully in my report.

### 2022.01.21

Over the break I:

* Previously users could view their own profile and author pages, but they could not view other profiles which made them a little pointless. This took some consideration, and I've now added the ability to view other profiles. The most natural option would be to have profiles be on the /author/ URL, however for each page that is displayed there must be a corresponding markdown file. First, this means that I would need to add support for the CRUD actions on the markdown files which would be quite complex. Second, the site would need to be regenerated for the pages to be visible. Finally, these would need to be checked into git/mercurial which adds further complexity. As such, user profiles are instead viewed at the /account?user=carlinmack URL. This allows for the Javascript code to use the query string to query the database and render the page. This is now linked to from comments that users make.

* Due to the previous, I've added usernames as a compulsory field for profiles. I thought I could get away with just using emails and names, however neither of these are suitable for placing in a URL.

* I've added notifications which can be marked as read and feature relative dates. I spent some time investigating relative dates frameworks before simply implementing it myself. I still need to implement the ability to link the comments system into the notifications. Also, I'm thinking that I could create an admin role that would be able to create announcements using the notification system, however I need to consider how this would work.

* I've added affiliation, description, website and a profile picture to the user profiles. Uploading files for profile pictures requires some thought as you are accepting user files. I want to add checks on the magic bits of the file so that we are only accepting pictures, however there's a complication and I think I should change from CommonJS to ESM. In short, ESM node packages are not compatible with CJS ones, but CJS are compatible with ESM. Additionally, there is a choice to be made about storing the files in the database or on the web server. It is better to store files of the size I am on the server https://www.sqlite.org/intern-v-extern-blob.html so they are.

* I've also added an /account/create/ route to set these parts of the profile more naturally.

* I've added the ability to add a ?next= parameter to a URL to forward the user to another page. This is used with logging in, so that you can be redirected to the entry you wanted to comment on for example.

* I've added (more) client-side and server-side validation for forms.

* I've added success and warning messages to provide user feedback. These are set in cookies sent by the web server and are displayed on the redirected page with Javascript. These provide a lot of benefit as they notify users why they were redirected, how their form input is incorrect and what fields were updated if they were successful. Also a warning message is displayed when Javascript is disabled and the user is accessing a page without it (such as the comments, log in pages).

* I've added a 404 route. This is not set on the current AFP.

* I've added the log out button

### 2021.11.23

In our meeting on Friday, I recapped our meeting with Fabian. The main outcome of this meeting is that it is clear to both sides of this that the two projects are split, and I will provide some work on the first part stuff that Fabian can't do himself. Fabian does seem interested in the features that we are implementing, but it depends on the implementation and what would be introduced with them.

I then introduced the work that I had done this week, but realised that I did not fully implement the authoring comment feature before the meeting. I have however disabled commenting for users who are not logged in. At this point, Jacques mentioned it would be nice to store the strings in the interface in one place to make multilingual support easier. This is a feature that is well integrated into Hugo, but this is not a priority for this project. Finally, I detailed how I am accounting for users that have JavaScript disabled, confirming that I am accounting for graceful degradation. 

We then looked at the Gantt chart and discussed my priorities for the next few weeks. We agreed that I will look into statistics, user profiles and notifications over the next three weeks (until the end of term). At that point we will re-assess where we are, and consider priorities over Christmas.


### 2021.11.17 Meeting with Fabian

The meeting on Tuesday was mostly Fabian updating me on the status of his integration and asking a couple questions about my implementation.

While Fabian's integration is faithful to my project, there are some key differences. In no particular order, I will list the changes that have been made:

* The AFP tooling is an Isabelle/scala component and eventually all Python will be replaced with Scala
* For now the python scripts have been moved beside the other Python sitegen files
* There is now an author metadata file which maps "authorID": {name: "Full Name", websites: ["url.com",], emails: ["name@a.com"]}. This prevents the problems with authors with the same name, and adds support for multiple homepage URLs and Email addresses. Fabian notes it is quite important for some authors to have different email addresses per entry.
* The format of the entries is now TOML instead of JSON. In principle, this is due to the lack of comments in JSON and YAML relying too heavily on whitespace. TOML isn't perfect, but it is preferable to the others
* The build pipeline is now written in Scala https://foss.heptapod.net/isa-afp/afp-devel/-/blob/branch/website-redesign/tools/afp_site_gen.scala and generates a Hugo project which can then be built with Hugo.
* All of the classes have been given a formal structure so that we can manipulate them https://foss.heptapod.net/isa-afp/afp-devel/-/blob/branch/website-redesign/tools/metadata.scala
* It is Isabelle philosophy to only keep source in the repository and leave out all the generated artefacts, and so the generated entries aren't checked in
* Instead of requiring the AFP "browse theories" html to be generated at build, Fabian is instead wanting the theories interface to start collapsed and then the user can dynamically load the theories with JS. This makes the build fast and the website fast for the user. There is not yet an implementation of this dynamic HTML loading.

What follows is a description of the questions Fabian had:
* I did not check the RAKE keyword extraction code to the library, and so no one else could generate the keywords. This was because I was using a non-official fork of a RAKE implementation (that granted, did have 100s of stars on GitHub). Fabian tried out rake-nltk and would like for me to try if this is a worthy replacement.
* In terms of Hugo, Fabian is less confident and would like my help with this. I am happy to supply this help, but it raised some complications about how we can collaborate given Git vs Mercurial. Unfortunately, Heptapods or Mercurial (unsure which) doesn't support forking so it is not possible for me to make merge requests against his branch. We had quite an extensive conversation here, and in the end we decided that the Hugo files would be extracted to a sub git repository and we would collaborate on that. We could then integrate the changes ourselves: me, using the git sub-repo and Fabian committing the changes into Mercurial.
    * As such, I'll be contributing the part one advancements (mobile, etc) to Fabian's repository for now. Eventually, I will change the format of the part one repository to use the new format so I can integrate it into the live website, but I have a little too much on my plate at the moment.

At the end of the meeting, I introduced the types of features we are thinking of. We decided though that the two parts of the project are completely separate, and only after the end of Part 2 will I announce it and it will be evaluated by the AFP team.

### 2021.11.12

In our meeting on Thursday, I demonstrated the comments that I added to the site this week. As in the previous update, there is a discussion section on each entry where users can add comments using Markdown syntax. I briefly explained why I made the choices that I did, and Jacques suggested that I add support for Latex, as this will potentially be used by people commenting. 

We then had a discussion about moderation, and who should be able to remove bad comments. We imagined there could perhaps be a moderator or maintainer role that would be able to remove unhelpful comments, as well as the author/s of the entry.

I then brought up notifications, and that I've decided that it would be wise if only people who signed up for the AFP received notifications about comments. This is because 1. they would be confused about receiving such emails 2. they would have no way to opt out of being notified.

In terms of future work, this week I will add email to the user account system and replace the input of name and email with an authenticated system using the users signed in details. I will also aim to ensure that the API won't be able to receive un-authenticated requests. 

Jacques suggested I create a Gantt chart to outline how I expect to spend the remaining time. Also I have been invited to present, so I will prepare a presentation for Friday, December 3rd


### 2021.11.10

This week I worked on Isso integration. I set it up and got it working with the database on one page of the AFP. 

Next, I worked on adding a discussion for all the entries in the AFP. I intended to add a separate subpage (i.e., /entries/real-power/discuss) however Hugo doesn't really allow subpage creation like this: I would need to make Markdown files for all the entries. This is easy programmatically, but a bit redundant given the content of the page is the same. Considering this, I realised that this pattern (separate discussion page) is pretty unique to Wikipedia, and users might not expect to find the discussion on an additional page. As such, I added the discussion under the entire article, and added a separating divider to show that it is not a part of the entry. 

One thing that then needed to be considered is article length. If there are many theories, the discussion would be far down the page. As such I added a "Show all theories" button so that the page length isn't excessively long.

Next steps here are to have Isso integrate with the account system. When a user isn't logged in, they shouldn't be able to comment and they should be prompted to sign in. If a user is logged in, the name/email fields should be removed and Isso should use the account details to post the comment. Additionally, I think I'll remove the number of comments thing and add a "Discussion" header.

### 2021.11.06

In the meeting on Friday, I started by recapping the previous meeting and the progress update I made on Wednesday. In the meeting we had discussed that it is important to keep a limited number of languages. Therefore, it was unfortunate discovering the commenting server I previously landed upon is implemented with Python. There seems to be only one Node+SQLite commenting server: Shnack.js. Unfortunately it does not support Markdown, which is one of the most basic features and would be needed for our implementation. I then re-evaluated whether Hugo comments are a viable path to investigate. It turns out that you can only re-render a small part of your website at a time using an environment. This means that it would be quite performant to re-render the comments pages when someone comments. I presented these two options: introducing a Python server and implementing a commenting server, and we decided that it would be best to go with the former. This week I will start this integration.

I then introduced the wireframes I created over the past two weeks. They still need iteration, and consideration. While we were looking at these, Jacques raised the possibility of starring entries and receiving notifications for replies and updates. I think these are all great ideas and would immensely improve the AFP, however one step at a time :)

From these wireframes I started implemented some of the pages including the settings/edit page. As I demonstrated, a downside of having Apache serve Hugo and JS fetch the dynamic content, is the brief flashing as data is loaded. This is unfortunately unavoidable as long as we are keeping Apache at the top of our web server. James suggested that we could have a solution which serves the static content as normal but renders the dynamic content. This would be interesting and nicer for the user, however I think we are constrained to keeping Apache.

In other news, I had a little diversion to try swap RAKE for YAKE due to a larger project that opted for it. They perform similarly, but it is difficult to tell which one produces better keywords. As such it is not worth swapping out, as the change would have to be justified in the report. Also, development on the MInf features will now live on the `minf` branch, and the Fabian development will live on the `main` branch like before.

I have also continued writing, and Jacques is happy to wait awhile longer before having a look and giving feedback on the process.

### 2021.10.29

In my meeting with James today, I first introduced the wireframes I created over the week. They outline some of the pages I want to introduce, but I haven't got around to showing email verification, commenting. These will be iterated upon and improved soon.

We briefly went over the first couple pages of my report that I had written. 3 of the 4 theorem provers that I'm covering in the background used Zulip, and I introduced it to James. It is a Slack-like service that is currently used by Isabelle users. I clarified that the new discussion pages are serving the functionality of GitHub Issues that other projects have, rather than trying to replace the Zulip.

Next, I demonstrated that I fixed authentication and logging out this week. In terms of future implementation work, I will begin tentatively implementing some of the features from the Figma I shared previously. This is more to make the prototype easier to use, rather than to fix the design in place.

Finally, we discussed why node and express were chosen and if there were other options. We looked at an overview of web frameworks to see our options, and decided that they were both appropriate.

### 2021.10.23

In our meeting on Friday, I first discussed the difficulty I had in starting writing. This was due to the lack of clarity of how the Part 2 of the MInf report should be structured. I therefore looked through the outstanding part 2 reports from previous years, and found different approaches. I ended up deciding on a short summary of part one in the introduction, and then leading into laying out the motivation, objective, etc of second part.

During the week I also created some functional and non-functional requirements. I questioned the scope of the project — for example, should we include submission or tracking changes to an entry? Jacques was onboard with all proposed ideas, however warned about increasing the breadth of the project as the workload can become too much. He encouraged fulfilling all the requirements of any subsection of the requirements as possible, as it is important that features are fully functional.

I then introduced my development progress for the week. I partially implemented authentication using passport.js. This is a popular library that servers as middleware for node applications. It interfaces with the local SQLite database, and the salting and hashing of user details is provided. Unfortunately, I'm having problems with persisting user log ins, and I think it is a cookie problem.

Finally, Jacques again prompted for the user flow diagrams and I will get these done this week, as well as providing a very rough first draft of my introduction and background chapter.

### 2021.10.16

In our meeting on Friday, I demonstrated the system I had created over the previous week. Client requests are routed by Apache to a Node server, which uses Express to handle GraphQL requests. The request allows for CRUD actions on the SQLite database. Next, I will make this example applicable to our use case.

We then looked into what we should be doing in terms of the timeline set out by Barbara Webb. We completed the form that ensures we are on the same page. The next required piece of work is to create a draft background chapter, due next week. I will therefore prepare this for our next meeting.

I still need to create prototypes of the user flow of authentication. We then had a conversation about authorisation (what pages should be accessible by which people). James mentioned that GraphQL would allow us to query the more complex user group relationships. 

Finally, we discussed whether this time still works, and moved the meeting to Friday at 11:15am for the foreseeable.

### 2021.10.08 

I started the meeting by explaining the difficulties I had in getting a web server running on my raspberry pi. This was unfortunate, and I had to continue researching my options without being able to experiment. I ended up going down the route of Apache modules, the PHP SQLite extension and how that could be integrated with Hugo. There are two options for serving dynamic content with Hugo in this way. The first is to have an intermediate step which creates the data necessary for Hugo to generate the User account pages statically. These would only be served to a user if they were authenticated and authorised. The other option is to generate PHP pages with Hugo, and have PHP interface with the database.

James asked if I had looked into GraphQL, which I had but I wasn't sure how it fit at the moment. He explained that GraphQL would serve as the middleman between the client and the database, and so we could have JS do the work of PHP. This is much more attractive to implement, and would reduce the amount of new technology to introduce to the AFP tech stack. James mentioned that Neptune is one service which is available but will investigate alternatives.

In terms of work in the coming week, I will storyboard the "user journey" of authentication, making comments, etc. Additionally, I will set up a local webserver and SQLite, and see how it goes. If it is successful, it will be a strong indicator that this is the foundation for the rest of this part of the project. Finally, Jacques requested that I prepare some functional and non-functional requirements, and I will aim to do this for next week.

### 2021.10.01
I started the meeting by recapping the meeting with Fabian to Jacques. Next, I introduced Jacques to the investigation I did about commenting solutions. There are four main options, and we went through them. Staticman is disqualified as it relies on interfacing with git which is incompatible with the upstream AFP project. Both Talkyard and Remark42 are good options, however they would not interface well with the broader idea of AFP accounts. Therefore, Isso seems the most compatible option.

Jacques mentioned that it would be good to storyboard the flow of signing into the AFP etc, to figure out how the AFP account idea would work.

Finally, we briefly discussed how authorisation would be performed. In my research, most people rely on Netlify to provide this, however this would be incompatible with the AFP. James brought up that someone he knows has good experience with NoSQL/GraphQL databases and this might be a good area to investigate. Jacques warned against hand-rolling this as it could become the entire project worth of work.

### 2021.09.30 - Overview of options for "talk pages"

Disqus is the most popular option currently, however there are concerns around privacy (https://supunkavinda.blog/disqus).

You can find links to the options below in this user contributed list in the Hugo documentation  (https://gohugo.io/content-management/comments/#comments-alternatives):

Non-JS:
* **Staticman** - open source and self-hosting available - Comments are made by creating a comment file (https://github.com/eduardoboucas/buildtimes/tree/0bdd9d3cc499bdb0e3182046fae80ce034e7169f/comments) which is then included in the website by regenerating the site. We should carefully consider this model before pursuing this. As it's using Hugo, people can include markdown.

Javascript:
* **Talkyard** - paid or self-hosting available - Looks nice, commentors need to provide a social media account or register
* **Isso** - free and open source - uses a SQLite Database. Has upvotes and downvotes (unnecessary for us) and it only threads one comment deep.
* **Remark42** - self hosted - seems promising, people can enter an email or comment anonymously. Uses Docker.

Javascript, unsuitable for us:
* Utterances - free - Uses github issues to store content? Cool proof of concept, but not appropriate for the AFP
* IntenseDebate - Not suitable, made for wordpress
* Graph Comment - paid - seems too fancy for our needs
* Muut - paid - website doesn't showcase features
* Commento - paid - however looks nice for a future project that requires it
* Hyvor Talk - paid
* Valine - cannot self-host
* Schnack - demo doesn't work
* Cusdis - too simple
* Mouthful - also too simple

Of the four at the top, it is hard to find a clear winner. In summary:

|                                           | Staticman | Talkyard | Isso | Remark42 |
|-------------------------------------------|-----------|----------|------|----------|
| self-hosted                               | 1         | 1        | 1    | 1        |
| Markdown                                  | 1         | 1        | 1    | 1        |
| Threading > 2 levels deep                 | 0*        | 1        | 0    | 1        |
| anonymous/email only to comment           | 1         | 0        | 1    | 1        |
| Comment using an AFP account              | 1         | 0        | 1    | 0        |
| email notifications for replies           | 1         | 1        | 1    | 1        |
| Fast loading of comments (no JS)          | 1         | 0        | 0    | 0        |
| Not-regenerating the site on each comment | 0         | 1        | 1    | 1        |


Isso is a strong contender, but is just a bit too simple in terms of presentation (can only thread one level deep). Talkyard is good, however commenters have to link a social media or sign up with Talkyard to comment. Staticman is interesting as it incorporates the comments into the static site. However having to wait for the website to regenerate to see your comment is a bit unfortunate. I don't think there will be enough traffic that it would be a problem, but it's something to think about. 

However, if we're planning on have people create accounts on the AFP, and then be able to comment with that account, I think only Isso and Staticman would be able to do that? Personally, I think that having people use their email is good enough, but there is a tradeoff.

### 2021.09.29 - Meeting with Fabian

First, I present a summarisation of what was promised in the first part of the MInf paper:
 - Design Improvements: this primarily concerns mobile design and dark mode, but also improving the topics page
 - Web Feeds: RSS (and Atom) feeds could be introduced for most pages, allowing authors to get notified when someone uses their theorem or to allow people to subscribe to a topic.
 - Accessibility: An accessibility audit should be performed, and issues fixed.
 - Functional Improvements: Code browsing and search were areas specified where improvements could be made.
 - Improving Entry Maintenance: This would add the ability to edit the metadata of an entry using a browser.
 
Second, I would like to introduce a potential part of the project that I discussed with James at the celebration we had last week.

During summer, I did some work on a Wikipedia-adjacent project called Scholia. This project is similar to Google Scholar, but uses Wikidata as its source of information. (Wikidata is a free and open knowledge base project, as Wikipedia is a free and open encyclopaedia) For example, here is the Scholia page for Jacques https://scholia.toolforge.org/author/Q102254467

I propose that a part of this project could be investigating the integration of the Archive of Formal Proofs with Wikidata. This would not replace the AFP, but surface it to a wider audience. One benefit of this, would be allowing for the collection of all implementations of the same proofs in one place. I know there are other projects that are trying to do this, however there is something which I don't think they can compete with. As Wikidata is a knowledge graph, it can be queried with SPARQL allowing us to see gaps in the coverage of proofs and also the relative coverage of different proof languages. Another benefit of this would be able to add links to relevant Wikipedia articles, the same proofs in other languages etc. to AFP entries.

The work of this sub-project can be split into finding the correct way to integrate the AFP and importing the information. I think this would make for a good chapter and I think this outreach would dovetail nicely with the "social" theme of this part of the project.

In terms of caveats, it is unclear what the correct way is now, and therefore it is difficult to estimate the amount of effort involved. It could be relatively simple, or very complex, however I think it is a worthy investigation.

### 2021.09.26

In our short meeting on Friday, we spoke about the future directions of the project. Jacques highlighted going down a social avenue, introducing comments and conversation about entries. I suggested that this sounded similar to the lean github-repo-per-entry model and Wikipedia talk pages. After some discussion, we felt that a talk page model was most appropriate as it provided a separation between canonical entry content, and user generated discussion. We thought about how it would be nice to be able to suggest lemmas, however settled on talk pages being enough for this purpose.

Jacques also highlighted increasing the engagement with the AFP using user profiles and statistics about viewing and use of authored entries.

We also discussed the completion of work from last year, like the theory pages, mobile design, and other small details. Jacques stressed that these must stand alone to be featured in the report, but can be done regardless.

*Summarisation of what was promised in the first part of the MInf paper:*

 - Design Improvements: this primarily concerns mobile design and dark mode, but also improving the topics page
 - Web Feeds: RSS (and Atom) feeds could be introduced for most pages, allowing authors to get notified when someone uses their theorem or to allow people to subscribe to a topic.
 - Accessibility: An accessibility audit should be performed, and issues fixed.
 - Functional Improvements: Code browsing and search were areas specified where improvements could be made.
 - Improving Entry Maintenance: This would add the ability to edit the metadata of an entry using a browser.
 
*Potential part of the project.* I discussed this with James at the celebration we had last week.

During summer, I did some work on a Wikipedia-adjacent project called Scholia. This project is similar to Google Scholar, but uses Wikidata as its source of information. (Wikidata is a free and open knowledge base project, as Wikipedia is a free and open encyclopaedia) For example, here is the Scholia page for Jacques https://scholia.toolforge.org/author/Q102254467

I propose that a part of this project could be investigating the integration of the Archive of Formal Proofs with Wikidata. This would not replace the AFP, but surface it to a wider audience. One benefit of this, would be allowing for the collection of all implementations of the same proofs in one place. I know there are other projects that are trying to do this, however there is something which I don't think they can compete with. As Wikidata is a knowledge graph, it can be queried with SPARQL allowing us to see gaps in the coverage of proofs and also the relative coverage of different proof languages. Another benefit of this would be able to add links to relevant Wikipedia articles, the same proofs in other languages etc. to AFP entries.

The work of this sub-project can be split into finding the correct way to integrate the AFP and importing the information. I think this would make for a good chapter and I think this outreach would dovetail nicely with the "social" theme of this part of the project.

In terms of caveats, it is unclear what the correct way is now, and therefore it is difficult to estimate the amount of effort involved. It could be relatively simple, or very complex, however I think it is a worthy investigation.

### 2021.04.21 

In our meeting on Wednesday, we discussed the email that will be sent to the AFP mailing list. Jacques gave a list of advice for both emails, and I will draft emails with respect to his and James's changes. 

Additionally, I updated them on the new changes I have made to the AFP. These were: adding the banner and updating the about section. James requested that I further distinguished the meta about section by adding a border around it, which I complied with.

Finally, Jacques suggested I prepare for the marking meeting by asking if I should give a demo. If so, I should prepare and script it, ensuring to demo it side by side with the current AFP. Additionally, I should recap the instructions and get in touch if I have any questions.


### 2021.04.16

In the meeting we discussed the next steps of the project. We first reflected on the submission, before moving on to the data release. Jacques was happy with the README that I created for it, and I will create a release on Zenodo soon of the current state of the AFP. After I do this, I will email Jacques and James and draft an email to Shay Cohen

I then quickly updated them on the changes I made to the AFP post release. I have improved the autocomplete by using the browsers default autocomplete UI <datalist>, rather than a custom <div> implementation. This reduces the amount of custom code and increases reliability plus some nice features like using the users colour mode. I also changed the download links to be buttons on the download page as this makes it a bit clearer. I am keeping a note (summer.txt in the repository) of the changes I am making over summer so that they aren't forgotten by the time the project is revived next academic year.

Next we discussed the strategy with Fabian and releasing the redesigned AFP to the broader community. We decided that we will draft two emails, for Fabian and the mailing list, to be sent mid next week. Before this, Jacques wants to change the domain to a custom domain (afp.theoremproving.com) and add some information to the site about how this is a reimagining and nonthreatening.

Jacques also mentioned that the redesigned AFP code should be publicly released under an appropriate license after the board of examiners meet in June. Before this release, the code should be commented and a README should be created explaining the project.

At the end of the month there will be a meeting with my marker to discuss the project. We will meet before it to talk about preparation.

Finally, Jacques requested that I send the ArXiv paper to the AIML mailing list for anyone who is interested. 


### 2021.04.02 

On Thursday we mainly spoke about the status of my report which is due soon. Jacques gave me general feedback as well as notes on smaller details. In paticular, the background chapter needs a lot of work as it is the foundations of the rest of the work and currently there is a lot of irrelevant information. We decided that I will have a decent draft done by Monday/Tuesday and a final draft due by Thursdays which Jacques and James will give final feedback on, on Friday before submission on Monday.

Finally, we discussed the changes that Jacques made to the evaluation paper. We are all happy with the paper and will all do one final review before submission soon.

### 2021.03.20

On Friday we had a short meeting after the AIML Lab meeting instead of the usual hour long call. We first spoke about the interviews which were successful and I got all the feedback I required from them. Jacques encouraged me to follow up on Mark and interview him as well.

Additionally, this week I created the AFP metadata release and I am now just waiting for feedback from Jacques and James. There is no rush for this or the evaluation report, and will be seen to in the coming weeks. 

Finally, I wrote up instructions for running the AFP locally in the README. 

In terms of next steps, I am now going to focus on writing up my report as all the main tasks are completed. I have also finished the large coursework I was worried about, so I have more time to write. Jacques suggested I use a traffic light system to communicate the state of each section and I will definitely use this. 

### 2021.03.15

In Friday's meeting, I described how I had not made much progress with the AFP due to a coursework, however I would like to plan the tasks for next week. We then discussed the state of the survey and who would be good participants. After we created a list of five people, I committed to emailing them for their availability on Monday, with hopes to perform the evaluation before the next meeting. 

James made some progress with formatting the evaluation paper, and Jacques said he would fix it over the weekend. 

I presented my project at the honours project day on the previous Wednesday and it was very successful. I spoke to lots of people and answered some pretty in depth questions. In particular, Shay Cohen queried about what metadata we stored about the theorems and whether we could give him a copy. This is obviously possible, but Jacques suggested creating a proper release of the dataset with descriptions etc. This would give us another contribution for my report, with a DOI number, and the data could potentially be useful outside of my project.

Jacques also noted that I should include my honours project day poster in the appendices of my report.

Jacques requested that I write up some documentation so that he can build the website independently and check that it works. I should hopefully be able to prepare this before the next meeting. 

I mentioned that see the theory browser as in a bit of a beta stage right now as I would like for the lemmas to be collapsible. This is easy to implement naively, however I would like to do it properly so that it is accessible and nice.

Finally, Jacques asked about me doing the MInf and I'm pretty sure that I will do it as there are enough courses for me to do. I have yet to confirm it, but I don't think there's anything preventing me. Jacques also asked about my summer plans and I replied that I do not have any. Jacques mentioned that there may be money for me to work on this over the summer, however he can make no promises. I would greatly appreciate this work if this money is available.

### 2021.03.07

In the meeting on Friday, I reported on my progress for the previous week. The largest part of my work was on the evaluation paper in which I did the following:

* Inserted the answers for the long-answer questions and any other questions which I left out.
* I swapped the percentages in the figures for raw numbers as they are easier to compare
* I added two paragraphs to the analysis, discussing the demographics and how significant the population is

Jacques volunteered James to fix up the formatting of the figures to get it more ready for publication.

I also did a large re-read and redraft of my paper as I was unsatisfied with it, and I would like to start handing off chapters for review soon. I think starting with chapters 4 or 5 would be good, but I want to first fix some things and expand it a little before this. I will send an email tomorrow when I'm happier with them.

I attempted to make progress with SideKick however the flat structure of the document was proving challenging. Jacques encouraged me to continue going and see how much progress I could make.

I've signed up for the Honours Project Day, so I will briefly prepare for that in the coming days.

Finally, I still would like some feedback on the interview script before I contact the participants. I will send a separate email with this.

In terms of next steps, it's: redrafting report, sidekick, preparing for interviews

### 2021.02.28

In the meeting on Friday we first discussed the AFP evaluation paper. I accepted Jacques' changes but I was confused about the large reordering that he suggested. After a discussion we finally realised that the problem was that not all of the results are surfaced as figures in the results section. After, we agreed that they should be shown in full, and all the analysis commentary should be merged. Hopefully, we can all agree it is in a publishable state by this Friday. 

Afterwards, I reported my new improvements to the AFP in regards to the statistics page, which I fixed, and the search results, which I redesigned. The result is an incremental, but necessary, improvement. 

We then spoke briefly about the script. I outlined the tasks I had planned (5 think-aloud tasks, 6 multi-choice questions and 2 long answer questions) and the rough length of time it would take (30-45 mins). I'm planning to record them so that I can rewatch and get quotes from them later. I would like to start reaching out to participants next weeks and organising time slots for the week after.

I have also continued writing and we will discuss redrafts etc in the coming weeks.

Finally, Jacques prompted me about the SideKick and I promised to keep exploring options to get this working. 


### 2021.02.21

Redesigned the search page

![image](https://user-images.githubusercontent.com/6676843/108632789-b9dd1400-743e-11eb-928e-1a79f19cc7b6.png)

I currently can't update the live site as I'm waiting for this PR to be merged https://github.com/Homebrew/homebrew-core/pull/71523. If it doesn't get merged I can revert the changes that depend on the latest version of Hugo.

### 2021.02.19

Hello,

In the previous week I have achieved several things:

* Wrote a thousand more words in my report, bringing it to 7,000 words over 30 pages. I’m not sure yet which section is most complete/ready for review, but can get a chapter or two ready for evaluation if you would like.

* I made the improvements which James requested in his feedback on my AFP Eval paper. Jacques it would be great if you could also provide feedback 👍

* It wasn’t something I had planned to do, but the search interface felt very incomplete so I did a paper prototype iteration which resulted in this. I haven’t implemented it, but will do so before the evaluation
    *  ![image](https://user-images.githubusercontent.com/6676843/108508151-5d84c380-7289-11eb-9db9-eb98e10dc03e.png)

* Started the script for the in-person evaluation https://uoe-my.sharepoint.com/:w:/g/personal/s1724780_ed_ac_uk/EVXsEy-VpZVDkEtRvnYo4VQBLLYzl1jEeOsKGVJcWesAGg?e=9xSUkH It requires work still, but the rought idea is:
    * Perform six tasks while thinking aloud. 1. Get them familiar with the changes 2. See how users naturally choose to perform tasks and how they react
    * Answer 10-20 multiple choice questions, some from the original survey and some new
    * Answer 5-10 long answer questions
    * I’ll take short notes during the evaluation, but will record the sessions so that I can capture quotes. 

* I didn’t make progress on SideKick, but I will make a start after the script is finished.

Thanks, will see you in the lab meeting, Carlin MacKenzie



### 2021.02.12

In the meeting, I started by summarising my progress, namely finishing a full draft of my evaluation paper and implementing site generation. The latter captured the most interest and I explained how it worked. The main feedback here was that it was good, however it would be beneficial to parameterise or generalise it so that it was easy to self-host it. I think that there may be limitations with the platform that it is implemented on, GitHub Actions, but I will look into it.

The evaluation draft will be reviewed by Jacques and James for next week when it should hopefully be in a place to publish after requisite formatting.

The next step for the following week is to continue writing, which implies completing the evaluation steps which I have previously skipped — accessibility and performance (Google Lighthouse). I also mentioned my intentions to do a more involved in person evaluation which will give rich, qualitative data for my write up. This was encouraged by Jacques, and I will draft a script etc over the reading week. 

Finally, Jacques signalled that he would still like to see SideKick implemented at some level. I discussed my difficulties with this, but we came to a manageable compromise of listing all the lemmas in a collapsible list. I think this will be non-trivial, but worthy, endeavour which will improve the utility of the new AFP.

We agreed to skip the meeting next week, however I will write and send a summary email of my progress. 

### 2021.02.11

On Friday's (5 Feb) meeting, I didn't have much news to report on the project itself, but I mainly worked on the write up of the project and the evaluation paper. I wrote two sections in the report, suitability for production and design philosophy

My next steps for this week was to implement site auto-generation and polish the evaluation paper. Jacques asked which section I will work on next, which is hardest, however I don't have qualms about any of the sections except for the ones I can't write. 

Since the meeting, I have successfully implemented auto-generation and it updates daily at 4pm if the metadata/metadata file has been changed since. It works well and very quickly, the longest step is simply downloading the thys/ directory. This is also nice as I can easily make human documentation for how to generate the site from this

![image](https://user-images.githubusercontent.com/6676843/107641531-bdec8300-6c41-11eb-9c56-6a2dfe27f62e.png)

I have also created a final draft of the eval paper and sent it for review

### 2021.01.25 

My first task I set for myself over the weekend was to eliminate the iframes. As the HTML pages for the theories are not stored in the repository, I could either have Isabelle generate the HTML locally or download each theory. I chose to download each page as I didn't want to add a requirement for Isabelle. Similarly I considered using node js to handle the page downloading and manipulation as it has the best support for manipulating the DOM, however I didn't want to add a requirement for it. 

In the end I created a python script which, for every session directory in `thys/`, gets the list of theories[[1]](#01-25-1). For each theory, it gets the HTML for the theory and returns the body of the page in a <div id="<theory name>". These are then concatenated together and written to a file in a static content directory. There was a problem with one file that created a recursion error in the library I was using due to extreme nesting, I wrote to [isabelle-dev mailing list](https://mailmanbroy.informatik.tu-muenchen.de/pipermail/isabelle-dev/2021-January/017364.html) about this page, no reply yet. 

This script by default only generates files for new entries and is fast. However, running the script in full takes around 40 minutes so is very costly. I think most of the time is spent parsing the really huge pages which I don't think is entirely necessary as the manipulations could be done with regex's instead. However, the current method is much more robust than regexs.

When the theory pages are rendered by Hugo, it checks for the existence of a static file and then includes the contents on the page.

When I rendered the pages there was a problem though. It turns out that Hugo has a limit on the file size of the included content of 1MB. This is extremely low and was worrying. I made a comment on the [Hugo forum](https://discourse.gohugo.io/t/error-calling-readfile-file-is-too-big/25460/7?u=carlin) and tried to figure out what a solution could be. To get the pages to at least load, I deleted all the HTML files > 1MB (227 files, the largest is JinjaThreads at 22MB) and adjusted the page template to display the iframes if the static file isn't found. I was thinking about two solutions:

* Instead of having Hugo render the pages, I could render the full page with python and have Hugo display the static file. The problem here is that I would have to manually update the other parts of the page, which is what Hugo is supposed to do.
* Split the concatenated theories into theory files and include them individually. This is *fine* but it would mean that thousands of HTML files would be generated and would just be very messy. Finally this doesn't help for entries like JinjaThreads which only has one theory.

Fortunately, neither of these options are necessary as the contributors conveniently removed the file size restriction the day before — I just need to wait for the next Hugo release (should be quite soon).

I then refactored my python code to make it DRYer. 

My next step is do the sidekick-esque feature. I felt that this may be quite easy as I thought the theories would look like this:

```
theory Independence
    theorem Closure
        proof inner
            lemma commutative-inner
            lemma ...
        
        proof outer
            lemma ...
            lemma ...
    
    theorem ....
        proof ...
            lemma ...
    ...
```

However after looking at Sidekick on a number of theorems, there is no universal layering. I would either need to parse the file myself 😬 or use the SideKick output 😬 or parse the Isabelle dump for every theory 😬. All options are pretty intensive. I'm going to focus on my presentation and the various reports while I consider the options. 

#### Summary

* I've replaced most of the iframes, but will replace all of them with the next release of Hugo
* SideKick is a large task, and will focus on my presentation and reports for now.

<a id="01-25-1">[1]</a> 
I get the list of theories from the index page ([example](https://www.isa-afp.org/browser_info/current/AFP/Syntax_Independent_Logic/index.html)) as they are not listed in alphabetical order, they are listed in sequence of their dependence — I mean that each theory is listed in such an order that it is not dependent on any that follow, but may be dependant on any previous.

This means that the order of the theories are currently different on the entry page versus the theory page, but I think this is potentially good? Requires discussion though, it's easy enough to fix.

### 2021.01.22

In the meeting today I first introduced the work I had done on the Browse Theories interface. Jacques provided feedback that the minimal scrollbars on Mac OS create a confusing webpage as it is unclear initially how the page can scroll. This is a natural effect of the iframes and not being able to resize the height dynamically. For this reason, the main next step is to stop relying on the iframes by directly using the content of the pages. There are a couple of options and they are a bit messy, but still possible.

I then inquired about the entry search which was discussed in the week prior. This search wouldn't really provide much on top of the Ctrl+F browser feature, so emphasis will now be placed on replicating some features of SideKick.

In the previous week I had added screenshots of the Microsoft Forms to the evaluation paper, and the next step is to provide commentary and analysis to these.

Finally, I have a presentation next Friday on this project and I will send the slideshow by Wednesday

### 2021.01.15

In the meeting, I first updated them on what I had done over the winter break. I introduced the paper prototypes I had made and explained how I iterated upon them until I was happy. After doing this, I used Figma to create an interactive prototype and asked for feedback. James commented I should integrate the Browse Theories interface and I subsequently made the prototypes for this.

When I was happy with the prototype, I started implementing the new design piece by piece. I started in a similar order to the prototyping, and made screenshots after each step. After updating every feature of the design, including pop-ups, I created a public repository on GitHub to use their GitHub Pages feature to host the thousands of pages which make up the AFP. 

During the live testing of the website I realised some design faults that I wasn't aware of. For example, the search box seems to be styled differently in Safari, and I did not account for larger page widths and made the design too responsive. I received other feedback on tweaks I could make, but it was overall well received. 

We then spoke about the next steps of the interface, namely:
	- Integrating with browse theories to some extent
	- Searching locally within an entry
	- Autogeneration of the site when the upstream AFP repository is updated
	- Progressing on sidekick

We also discussed the AFP evaluation paper. The main feedback was to make use of the figures produced by Microsoft Forms, but keep the longform write up for the report.

Finally, I will give a presentation on the 29th of my project for the second marker.

On a different topic, I brought up that I may switch to the MInf and wanted to ensure that I could extend the project adequately. Jaques expressed that there was lots of space for development and a Masters was definitely possible. 

### 2020.12.16 

At the start of the meeting I was reminded about the Search Survey, which I will send out individually today and hopefully have responses by Friday.

James has made progress with the yXML, but it is not as useful as hoped. James will look into the VS Code data and see if that is of any use.

I mentioned that I have cleaned up the CSS and HTML so that I have stronger foundations for the redesign. I could contribute the nice and valid CSS to the main repository, but this would probably be more hassle than it's worth.

I discussed the paper prototypes I have created and Jacques suggested I continue and create a walkthrough of the final prototypes for my report. We agreed that I will start implementation of the result of the prototyping in the new year.

I mentioned that I had not yet done anything with the results of the survey and asked whether I should create a graphical summary. After some discussion we decided to create a summary paper of the survey and the results, which we’ll publish on ArXiv in the new year.

### 2020.12.11

In the meeting, we started off by reviewing the survey to the Isabelle mailing list. Around 10 more people completed the survey before the deadline which was good.

We then spoke about my work on TF-IDF. I expressed that I preferred the results of the RAKE algorithm. Jacques suggested allowing the user to view more related entries if they choose to, and I think this is a good solution.

I briefly mentioned the figure I created of the current related entries, and I hope to include this in the report to demonstrate some of the example clusters.

After Jacques left the call, me and James discussed the difficulties in making changes to the codebase. James informed me that he was making some progress using the Isabelle dump tool and hopefully the result of his work will be useful for me in the future.

The survey demonstrates that SideKick and adding links to definitions are features in high demand. Unfortunately, it is very difficult to make progress on these features as documentation is scarce, and the generation itself is done in a foreign (functional) way. Hopefully, the survey can provide an impetus for the developers themselves to bring these features to reality — or at least communication about how difficult this would be.

I felt the issue that I could get the most progress on over the Christmas break would be the redesign. It will be beneficial for my report if I create some paper prototypes and get feedback on them, and I will try to contact Imogen, James, etc for their thoughts on these.

In terms of evaluation, it is quite difficult to comparatively evaluate two interfaces. I am hoping to leverage the survey I have already created for some of the evaluation, but it would be good to think about other methods.

Finally, I completed a couple more pages of my report, and I think I might have more content than Jaydn's paper from last year :)

### 2020.12.04

I made the graphic that I sent previously to help evaluate the related entries, but I have yet to try the TF/IDF to enhance the clusters. Feedback still appreciated:)

I added a couple more sections to my report and summarised the findings of the second survey. This can be seen on the Overleaf
https://www.overleaf.com/1392719762ksshxvfsvwvp in sections 2.4 Archives, 2.4.1 Github Repository, 3.1.3 Second Survey Design and 3.1.4 Results

I prepared for my second marker call which went very well and he was impressed by the progress I have made so far. He hadn’t expected me to have already written so much of my report.
 
In terms of next steps, I want to do the work I was meant to do this week, next week, when I have less concurrent deadlines. By next Friday, I should have an idea of what the next focus should be for over Christmas.
 
### 2020.11.28

On Fridays meeting, I explained that I continued to struggle with making changes to the HTML generation. At the start of the week, I spent some time becoming familiar with the syntax of ML and Scala. I then tried to make changes to code, but it was very difficult as I wasn't sure where or how the code was called.

So that I didn't have another week with little progress, I implemented the related entries feature. This feature is a python script which first creates lists of all the entries that share a topic, a dependency, and a keyword in the abstract. Then all the keywords that have more than 10 entries are discarded. Then a dictionary is created which stores a bijective map between related entries with their score. The score is calculated as such: each entry gets 0.5 points for a shared topic, 1 point for a shared keyword and 1.5 points for a shared dependency. Related entries with a score less than 2.5 are discarded and then finally the top three scores are chosen to be the related entries for that item. From my naive perspective this produces fairly similar related entries, but I'm not happy with my reliance on "magic numbers" as this makes it harder to justify. James suggested using TF/IDF to find keywords that are more unique and would hopefully provide more robust related entries.

For the rest of the meeting, James helped me go through the codebase and understand how the webpages are built. This was very helpful, and I now have a strong foundation for making progress on this.

Finally, I did forget to send a reminder about the survey, I have scheduled an email to send early Monday morning as a last-day-to-respond reminder. Hopefully, the urgency will make up for my forgetfulness.


### 2020.11.21

**HTML SideKick Output**

As I mentioned in the previous email, I managed to find where the pages are created and where the SideKick parsing happens. I subsequently messaged the developer Isabelle mailing list as I thought this wouldn’t be relevant to Isabelle users. Makarius replied and said that I should post to the users mailing list instead. I then sent an email to  users mailing list and received a thorough response. In short, Makarius showed me how to get the input for the “isabelle-context” parser which is useful and generalisable to the other parsers.

Unfortunately due to the delays in waiting for replies, and a test I had this week which was worth 25% of my grade, I didn’t manage to apply this knowledge and produce something which I can show you.

**AFP Search Survey**

I accidentally forgot to schedule the email to send on Friday morning, and sent it in the afternoon instead. I think this maybe affected how many people saw and answered the survey as it’s only received one response. I’ll further remind people on Monday if responses stay low.

**Next Steps**

I want to continue working towards the SideKick output. Specifically I want to see if I can access the same objects and import the parsing class where the HTML is generated. If I can do both of these steps, which seems likely, the actual creation of the SideKick in HTML shouldn’t be too difficult.

I will send a reminder to the Isabelle user mailing list about the survey this week. Please let me know if L. Paulson, Makarius, etc get in touch about seeing the results, I haven’t yet created a report but could do that this week.

### 2020.11.15 

In Fridays meeting I explained what I had achieved in the previous week and answered questions they had. We decided that the next focus should be on improving the Browse Theories interface. We also discussed how it would be good to allow users of the Modelling Lab to use the new search and give us some basic feedback on it. Additionally, I should send a reminder email on Thursday to the mailing lab to thank those that have responded and remind others to fill it out. Finally, I should prepare a summary of the survey results for eventual release to the maintainers of the AFP, and my paper.

For the record we also talked about:
 * how related entries could be found by using common dependencies, keywords and topics. 
 * a Great search would also return results from the Isabelle standard library, which provides no good browsing experience. This sounds like a very interesting project, but would benefit greatly from more advanced filtering for which logic the user is using.

### 2020.11.12

Added FindFacts search and autocomplete 

![image](https://user-images.githubusercontent.com/6676843/98980498-a8ed4000-24ea-11eb-98a4-6b22e7dc0897.png)

This represents a substantial amount of work. At first I thought that autocompletion could be provided by my search library however I misunderstood the feature — the 'suggest' feature actually continues to suggest items until it reaches the limit of relevancy. After this I was kinda stumped, I knew that I could do search that could return autocomplete suggestions, but I was kinda stumped about what I would be searching over, how could I get a phrase list. I knew that there wasn't such a thing provided in the project and I knew that I couldn't generate it myself. I archived this task and moved onto FindFacts integration. 

I created a very small proof of concept to get the data and how I would like it to be displayed. I then worked towards implementing it, however I kept getting CORS errors. I persisted and got the code working via the command line with deno, however I couldn't get it to work in the browser. I looked into the CORS errors and discovered that there was in fact no way to do this due to the server configuration. This was very sad and I thought that I wouldn't really have much to show for my work this week. I sent an email to the FindFacts maintainer and didn't expect much to happen. This was because the only choices for server config are block all requests, allow requests from one website, or allow requests from all websites.

As I wanted something to show for my work I decided to create a little mock up of what I would've liked to present:

![image](https://user-images.githubusercontent.com/6676843/98981537-13eb4680-24ec-11eb-8f93-6eaa06ecf01e.png)

After this I was googling around to see if I could get key phrases from documents and finally stumbled upon "keyword extraction". There's a lot of development in this field and I settled on Rapid Automatic Keyword Extraction as it fit the requirements I had (get unique and key phrases from individual documents). After some searching, trial and error I used https://github.com/zelandiya/RAKE-tutorial as it seemed the most mature and easy to use implementation. At first the results were really lacklustre, even after tuning the parameters and cleaning the input documents. This was because my original tactic was to get the top three 1 to 2 word phrases and add them to a set, then output it. I realised that there were a lot of keywords that only appeared in one document which would give bad search results. I then changed my algorithm to output the top 10 keywords, and then create the final set by outputting keywords that appear more than once (i.e. keywords that are in the top 10 for more than 1 document). This produces good results and requires no manual topic generation. 

After this I imported the topics list into a search index and used that to create my autocomplete list.

During the implementation of the autocomplete I received an email that the FindFacts API was now open for cross site access, and so I could implement the FindFacts integration. I still want to add the ability to view the code blocks in the AFP search, but I think this implementation is good enough to share as it is now.

I'm not sure how much time I spent on all of the above, maybe ~20 hours

And a link to the search https://beta.carlinmack.com/search

### 2020.11.04

Add search for topics and authors

![image](https://user-images.githubusercontent.com/6676843/98115249-861cb500-1e74-11eb-9414-be66f7e0db7f.png)

3 hours

### 2020.11.03

In the meeting we discussed how the new search for the AFP should prioritise exact matches and that stemming and other search techniques should be explored. I investigated how to do this with fuse.js and discovered that this library was relatively niche compared to other frameworks. Consequently, I spent a couple hours evaluating the different JavaScript search frameworks and summarised the results in the following table.

![image](https://user-images.githubusercontent.com/6676843/98048486-c55aef80-1dfb-11eb-9bb9-00c1f04ac90d.png)

I weighted each feature and created the linear combination for each framework shown at the bottom. Subsequently, I chose FlexSearch.js to be the search framework I used.

After a couple hours, I switched frameworks and was immediately rewarded with support for searching for diacritics.

![image](https://user-images.githubusercontent.com/6676843/98048322-6f864780-1dfb-11eb-88f9-49aa229f4362.png)

~5 hours total

### 2020.11.02

In Fridays meeting we reviewed the current state of my paper and discussed the search which I implemented. With regards to the former, we agreed that I should make comparison to other archives like: Arxiv, Github repos, Wikis etc. Also I should be aware for the paper in general to defend every decision I make with the project.

With regards to my search, we discussed how the accuracy of the search should be tuned a bit to return more accurate results, reducing false positives. Additionally, I should try stemming and tokenisation to improve search results.

This week I will focus on:
* Creation of a survey for the wider AFP mailing list
* Improving the search to be more helpful to the target audience
* Adding more sections to the background of my report about other archives.

### 2020.10.28

Added download button

![image](https://user-images.githubusercontent.com/6676843/97466742-d1394400-1919-11eb-8b2c-613a4ef61ebe.png)


### 2020.10.26

Over the past two days I implemented a basic search into the AFP. It actually only took 30 mins to find and drop suitable code in where it needed to be, however, the results were lack-lustre as I wanted it to be reactive. The current version of the search finds fuzzy matches in the title and abstract of each post, with a higher weighting for matches in the title. It reacts as you type and I've used mark.js to highlight the exact matches. 

![image](https://user-images.githubusercontent.com/6676843/97241069-5f041a80-17c6-11eb-8bbd-fa64a0538a29.png)

I have added information to the To Do about what improvements are needed.

7 hours, 2h yesterday and 5h today

### 2020.10.23

In the meeting today we reviewed the draft paper I submitted and the results of the survey. It was decided for next week I will:

* write up a summary of the survey results — potentially suitable for the paper
* make small changes to the paper that were discussed in the meeting
* start working on the first feature/highest priority from the first survey
* start drafting the survey and email to the wider Isabelle mailing list

So that for next weeks meeting we can assess and discuss:

* the draft paper at this point for the Form
* the work done so far for the next feature
* the survey for the Isabelle mailing list

### 2020.10.09 

**17.47**

In the meeting today we discussed the survey that I have written over the past week. There are the following takeaways:

* Ask more questions 
    * ask questions about specific pages
    * ask questions about browsing entries code
    * ask questions about design and layout
* This survey can take longer, while the isabelle mailing list survey can be shorter and less demanding
* Use an online tool like Google forms to collect responses.
* Making browsing theories more IDE like with jumping to definitions and other functionalities would be a good end goal to strive towards
* Displaying a linked, outline view of the proof would be very helpful
* Could display the proof like arxiv-vanity.com rather than just a PDF

### 2020.10.03

**23.37**

At the meeting on Friday, I mainly updated on the current status of the project. After
the meeting Jaques sent me the following next steps:

* *Write down the documentation
* I think we'll do an internal evaluation using the Lab's Isabelle users, we can gather
feedback on how things are and get a wish list of what they would like to see

Today I have written the documentation and setup the template for the LaTeX report. I
have also created an extensive todo list with my current thoughts for the project.

### 2020.10.01

**19.34**

Spent the past two days integrating the hugo project into the current `afp-devel/` project so that the site can be generated with `./admin/sitegen`. I've done this and the site takes 2 minutes to generate.

### 2020.09.30

**0.07**

Finished the statistics page which a mixture of python and hugo coding

![image](https://user-images.githubusercontent.com/6676843/94625536-f2f5cb80-0286-11eb-96fa-b8a2fcfc5b64.png)

4 hours

### 2020.09.29

**16.08**

Ordered older releases in descending order, finishing the entries page

1 hour

### 2020.09.28

**15.27**

add first chart

![image](https://user-images.githubusercontent.com/6676843/94445238-36f8ab80-0175-11eb-8ac1-b792409a2fb8.png)

2 hours

### 2020.09.27

**23.48**

Fix dependencies and add most used dependency statistics

![image](https://user-images.githubusercontent.com/6676843/94377773-06236280-00f2-11eb-9e25-e980f84c3d94.png)

~2 hours

**21.38**

Add used by and bibtex

![image](https://user-images.githubusercontent.com/6676843/94375421-75448b00-00e1-11eb-9fe3-e1e2ced54969.png)

30 mins

**19.07**

Added the dependencies for all entries. Only need to do the bibtex then they'll be done

![image](https://user-images.githubusercontent.com/6676843/94372361-bbdabb00-00ca-11eb-99a8-e60dacec972b.png)

2.25 hours

**1.12**

Created submission page, added static JS files, added contributors and extra history to JS pages. Page build time doubled for some reason but still only 35 seconds.

~2 hours

### 2020.09.26

**17.04**

Finished the topics index. Manually turned the topics file into topics.json with find/replace `^(\s*)([\w \-]+)$` -> `$1"$2"` and colons and brackets where needed

![image](https://user-images.githubusercontent.com/6676843/94344835-105d3800-fff0-11ea-9f11-c7f27518d4a7.png)

The categories are sorted alphabetically and the entries are sorted by date (oldest first) as this seems to be the pattern.

~1.25 hours


**14.05**

Re-added the license information and the previous releases. Need to reverse the order

![image](https://user-images.githubusercontent.com/6676843/94341456-62de2a80-ffd7-11ea-8c01-f7ff5001c10d.png)

~ 2 hours

### 2020.09.25

**22.12**

Created the start of the statistics page, the topics index and authors index

![image](https://user-images.githubusercontent.com/6676843/94316469-654a7100-ff52-11ea-9a1b-ff66dc8b0087.png)

~ 1.25 hours

**18.47 - Importing all the entries**

After realising that the metadata file is not in fact TOML, but ini, I created a script to convert each entry to json, and output author's websites and contact info to data/authors.json. As it is a script, I can rerun when the repository updates. The new version is on the bottom.

![image](https://user-images.githubusercontent.com/6676843/94299207-55706400-ff35-11ea-983d-0c7c94cce29c.png)

The ordering is different, but I'm not sure how the AFP orders them.

Every author also has a listing of all their articles

![image](https://user-images.githubusercontent.com/6676843/94299347-8a7cb680-ff35-11ea-94fc-4be8dc7a431b.png)

The entire site is generated in 6 to 10 seconds. Spent 2 hours importing the articles.

**14:00 - Second meeting**

Next steps are to make the current AFP feature complete with the current version.

### 2020.09.24

**10.21 - Status**

The current project takes content files written in markdown and entries written in JSON, and creates a static copy of the website into the public/ folder. This can then be directly uploaded/copied to the server.

What would need to be done to change the project to be fully generated by Hugo?

* Entries would be need to be converted from toml in metadata/metadata to json files in content/entries.
    * Time estimate: 2 hours
* Dependency generation would need to be examined and a plan created.
    * Time estimate: 2-6 hours. It's hard to say as I'm not sure what the scala outputs, but hopefully it can be modified to add/append to an array in the json
* Previous release in entries would also need to be looked into
    * Time estimate: 2-6 hours. Also difficult to say here, but hopefully a similar approach can be used
* Statistics will need to be converted from jinja2 to hugo.
   * Time estimate: 1-3 hours.
* The topics index will need to be generated.
   * Time estimate: 1-3 hours. I think I'll need to write a script to add the topic to each entries json file, and then creating the page will be fairly easy
* Create the submission form here https://ci.isabelle.systems/afp-submission/
   * Time estimate: 30 mins. Didn't realise this was a page as it's not on the same domain.
* Update the logic in the entry page
   * Time estimate: 1 hour. I did a basic implementation to suit the two pages chosen, but there is good logic that can be taken from the jinja2 template
* The entries/release and entries/browser_info directories (which stores the pdfs, html directories and tar/zips of the proofs) would need to be added as static files
   * Time estimate: 1 hour. They would need to be exported/copied to the static directory

So to have a fully featured hugo site, it would take another ~10.5-18.5 hours which seems reasonable. If we are to choose this route, this will open up the rest of the project to improving the UI and UX

Finally, you can view the current version of the site at https:// beta.carlinmack. com (without the spaces) :)

What would I like to change if we choose this?

* Make sure all the pages are valid by W3C standards.
   * We use a few invalid tags and attributes such as `<font>` and the name attribute on `<a>` tags. There are modern alternatives to these
* Change the entry pages to not be a key: value table
   * This format is very redundant and harder to parse than a standard layout.
* Move away from a table based layout
   * Depending on the users of the project, I would like to move to a div based layout that is styled with CSS grid where necessary.
* Add a search widget that isn't google and add it to the side bar
   * This is not something I'm too familiar with, but as there are only 560 articles it could probably be done on the client side.
* Improve the icon to an SVG version
   * The fidelity of the icon is poor and would be greatly improved with a flawless vector version.

However, I would prefer to contribute the base hugo implementation to afp-devel before any of the changes above. I don't think it's practical to work for a year on an implementation which can't be merged down the line.

**0.28 - Reviewing last years paper**

After reading last years paper, I better understand the current system. The implementation is ambitious and looks very nice. I wish that there was more detail, including reflection on what could be improved upon. I think it would be good to try recreate some aspects of this project, like the ability to edit the entries in the browser and the dependency graph.

### 2020.09.23

**17.45 - Other pages**

Implemented other pages with markup such as

content/search.md
```
---
title: Search the Archive
---

Use Google to search the archive. It will look in entry descriptions as well as in the Isabelle theories and PDF proof documents

{{< search >}}

Google may take some time to index new pages. Very new Submissions might be missed.
```

![image](https://user-images.githubusercontent.com/6676843/94043342-cb8c9380-fd9a-11ea-94c6-d6ee539c6929.png)

The only pages not implemented from the menu are the index page and the statistics page. I think the index page will be fairly easy, but need to understand how the current mapping works. The statistics page will need a bit of thought but shouldn't be too difficult.

40 mins

**16.19 - Reviewing the current repository**

I decided to checkout how the current generation works. I'm happy that the entries are stored in a toml file, this will be very easy to convert into json documents. It was surprising to see that the current solution is all hand made, this is a commendable achievement. Sadly, I don't think it's worth competing against a larger project like Hugo. In terms of the templates used, I think they are well developed and will be easy to convert into Hugo syntax.

*Why Hugo?*

I hope I have demonstrated how powerful and quick Hugo is to work with. Additionally, it removes the need for time spent improving the mechanics of site generation and focus can be directed at improving the site itself. Finally, this implementation already has more features than the current site with author pages. It would be trivial to add dependency pages which show all the theorems which are dependant on a theorem.

**0.10**

Added links to the pages and links to the author pages

content/entries/Syntax_Independent_Logic.md
```json
{
    "title": "Syntax-Independent Logic Infrastructure",
    "date": "2020-09-16T00:00:00.000Z",
    "draft": false,
    "authors": [
        "Andrei Popescu",
        "Dmitriy Traytel"
    ],
    "abstract": "We formalize a notion of logic whose terms and formulas are kept abstract. In particular, logical connectives, substitution, free variables, and provability are not defined, but characterized by their general properties as locale assumptions. Based on this abstract characterization, we develop further reusable reasoning infrastructure. For example, we define parallel substitution (along with proving its characterizing theorems) from single-point substitution. Similarly, we develop a natural deduction style proof system starting from the abstract Hilbert-style one. These one-time efforts benefit different concrete logics satisfying our locales' assumptions. We instantiate the syntax-independent logic infrastructure to Robinson arithmetic (also known as Q) in the AFP entry [Robinson_Arithmetic](https://www.isa-afp.org/entries/Robinson_Arithmetic.html) and to hereditarily finite set theory in the AFP entries [Goedel_HFSet_Semantic](https://www.isa-afp.org/entries/Goedel_HFSet_Semantic.html) and [Goedel_HFSet_Semanticless](https://www.isa-afp.org/entries/Goedel_HFSet_Semanticless.html), which are part of our formalization of Gödel's Incompleteness Theorems described in our CADE-27 paper [A Formally Verified Abstract Account of Gödel's Incompleteness Theorems](https://dx.doi.org/10.1007/978-3-030-29436-6_26).",
    "bibtex": "@article{Syntax_Independent_Logic-AFP,\n  author  = {Andrei Popescu and Dmitriy Traytel},\n  title   = {Syntax-Independent Logic Infrastructure},\n  journal = {Archive of Formal Proofs},\n  month   = sep,\n  year    = 2020,\n  note    = {\\url{http://isa-afp.org/entries/Syntax_Independent_Logic.html},\n            Formal proof development},\n  ISSN    = {2150-914x},\n}",
    "license": "[BSD License](http://isa-afp.org/LICENSE)",
    "usedBy": ["[Goedel_Incompleteness](https://www.isa-afp.org/entries/Goedel_Incompleteness.html)", "[Robinson_Arithmetic](https://www.isa-afp.org/entries/Robinson_Arithmetic.html)"]
}
```

![image](https://user-images.githubusercontent.com/6676843/93946409-3096a980-fd07-11ea-896b-9ee7326d1e1a.png)

~ 1 hour

### 2020.09.22

**17.56 - Author Pages**

From the data file

data/authors.json
```json
{
    "Andrei Popescu": {
        "website": "https://www.andreipopescu.uk/"
    },
    "Manuel Eberl": {
        "website": "https://www21.in.tum.de/~eberlm"
    },
    "Dmitriy Traytel": {
        "website": "https://traytel.bitbucket.io/"
    }
}
```
![image](https://user-images.githubusercontent.com/6676843/93913295-ded42c00-fcd2-11ea-84cd-d768d62c38b0.png)

~1.25 hours

**16.12 - Improvement of entry pages**

The `data/` files have now been deprecated and the website is now generated from

/content/entries/Zeta_3_Irrational.md
```json
{
    "title": "The Irrationality of ζ(3)",
    "date": "2019-12-27T00:00:00.000Z",
    "draft": false,
    "authors": [
        "Manuel Eberl"
    ],
    "olderReleases": [["Isabelle 2019", "afp-Zeta_3_Irrational-2019-12-28.tar.gz"]],
    "abstract": "This article provides a formalisation of Beukers's straightforward analytic proof that ζ(3) is irrational. This was first proven by Apéry (which is why this result is also often called ‘Apéry's Theorem’) using a more algebraic approach. This formalisation follows Filaseta's presentation of Beukers's proof.",
    "bibtex": "@article{Zeta_3_Irrational-AFP,\n  author  = {Manuel Eberl},\n  title   = {The Irrationality of ζ(3)},\n  journal = {Archive of Formal Proofs},\n  month   = dec,\n  year    = 2019,\n  note    = {\\url{http://isa-afp.org/entries/Zeta_3_Irrational.html},\n            Formal proof development},\n  ISSN    = {2150-914x}}",
    "license": "BSD License",
    "dependsOn": ["E_Transcendental", "Prime_Distribution_Elementary", "Prime_Number_Theorem"]
}
```

![image](https://user-images.githubusercontent.com/6676843/93901315-67979b80-fcc4-11ea-89e9-e4ee1188be03.png)

~30 mins

**0.56 - Creation of entry pages**

Initial implementation with data in the form (abstract shortened):
data/Syntax_Independent_Logic.json
```json
{
    "Title": "Syntax-Independent Logic Infrastructure",
    "Authors": "Andrei Popescu and Dmitriy Traytel",
    "Submission date": "2020-09-16",
    "Abstract": "We formalize a notion of ... Incompleteness Theorems.",
    "BibTeX": "@article{Syntax_Independent_Logic-AFP,\n  author  = {Andrei Popescu and Dmitriy Traytel},\n  title   = {Syntax-Independent Logic Infrastructure},\n  journal = {Archive of Formal Proofs},\n  month   = sep,\n  year    = 2020,\n  note    = {\\url{http://isa-afp.org/entries/Syntax_Independent_Logic.html},\n            Formal proof development},\n  ISSN    = {2150-914x},\n}",
    "License": "BSD License",
    "Used by": "Goedel_Incompleteness, Robinson_Arithmetic"
}
```

![image](https://user-images.githubusercontent.com/6676843/93832719-8d7d5b80-fc44-11ea-837a-547c1c0ab8ca.png)

Will change to using the frontmatter instead as it's not worth splitting each pages data like this

~1 hour

### 2020.09.21

**22.38 - Initial Implementation**

I thought I'd have a go at recreating the current website in Hugo and it's pretty succesful

![image](https://user-images.githubusercontent.com/6676843/93824403-69644f00-fc31-11ea-920c-e9468e298405.png)

Hugo is on the right and created from the directory structure of:

/content/entries/Syntax_Independent_Logic.md
```yaml
---
title: "Syntax-Independent Logic Infrastructure"
date: 2020-09-16
draft: false
authors: ["Andrei Popescu", "Dmitriy Traytel"]
---
```
/content/entries/Zeta_3_Irrational.md
```yaml
---
title: "Zeta 3 Irrational"
date: 2019-12-27
draft: false
authors: ["Manuel Eberl"]
---
```

In all it took around 2.5 hours to get to this stage

**18.35 - First thoughts on restructuring the project**

I've briefly scanned over the previous report and see that they chose to re-implement the site in Django. This is an interesting choice and I will revisit this when I later read the paper in full.

Due to my previous experience with it, and due to that site being static, my mind immediately goes to [Hugo](https://gohugo.io). Hugo is a static site generator written in Go, a statically typed, compiled programming language from Google. It allows for reusable components, functions, unlimited content types and support for generating pages from markdown, json etc.

As the number of different content types is relatively small, it wouldn't be too difficult to create an MVP implementation. In terms of integrating with the current dataset, there are a couple ways we could generate the site. We could have Hugo read from a JSON file that's generated from the backend, or we could have an intermediate stage that creates markdown files for all the articles and authors. This wouldn't be too complex as the markdown file would probably be very short like

```toml
date = "2012-04-06"
description = "very complicated proof."
tags = ["euler", "complicated"]
title = "a euler proof"
```

A benefit of this approach is that we don't need to change the database, etc to Django.

### 2020.09.17 - Create Wiki

### 2020.09.16 - Create repo with basic structure

### 2020.09.15 - Second Teams Call
- Introduced to James who will be assisting with the project

### 2020.06.10 - First Teams Call
- Casual meeting to familiarise ourselves with the project and each other

### 2020.03.18 - Pitch for being able to work on the project

1. I  am primarily interested in improving systems so that they are useful and accessible. I hate interfaces which are confusing and inconsistent and I would aim to improve both of these qualities of the AFP. Before this can be done an extensive survey will have to be completed to understand the needs of the users of the service. Once this is completed I imagine I could make improvements such as the following:
    1. Due to it’s simplicity the current AFP does well with consistency, but suffers in the area of discovery. I would move the search bar so that it is available on all pages to aid this. The search could be optimised to not rely on Google and have Google search as a backup option on the results page.
    1. I think the page for each theorem could be greatly improved, lots of the information that is written can instead be implied by the structure of the page. You don’t need to say “Title: “ if the sentence is large and at the top of the page. Additionally, the theories could be inlined on the page in collapsible boxes so that users don’t need to navigate away to view the theorems themselves.
    1. In terms of functionality, it would be nice to have author pages for all the theorems that each author has contributed. Currently authors link directly to their personal website which is nice, but should be included as a link on their author page.