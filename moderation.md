# Moderation

Who can moderate, and the tools they have: reports from members, edit history, reactions, polls, private messages, and a log of what moderators and administrators did.

## Moderators

Under **Admin → Users**, an administrator gives a member a role:

- **Moderator** moderates every forum.
- **Administrator** moderates every forum and runs the site (settings, forums, members, bans).

A member can also moderate some forums only: under **Admin → Categories & forums**, each forum has a field for its moderators' usernames, separated by commas. They can then do in those forums what a moderator does: lock, unlock, pin and unpin topics (but not [pin them everywhere](#announcements)); move them between forums they moderate; split and merge them ([below](#splitting-and-merging-topics)); edit and delete anyone's posts; delete topics; reply in locked topics; see deleted posts and edit history; remove members' reactions; add, close and delete polls; and deal with reports. Elsewhere they are members.

## Who may read and post

Each forum has two settings, under **Admin → Categories & forums**. Staff, below, are the forum's moderators, the moderators everywhere and the administrators.

| Read | |
| --- | --- |
| Everyone, visitors too | The default. |
| Signed-in members | Visitors are asked to log in. |
| Staff only | For everyone else the forum does not exist: it is not listed, its topics answer "Not found", search does not find them, profiles do not list them, and nobody else gets notifications about them. |
| Staff and the groups named | As staff only, but the members of the [groups](#groups) named in the field next to it read it too. |

| Post | |
| --- | --- |
| Members start topics and reply | The default. |
| Staff start topics, members reply | Announcements: members can answer. |
| Staff only | Read-only for members. |

Only forums everyone may read have [feeds](deployment.md#feeds-and-search-engines) and are in the sitemap. Locked topics stay closed to members whatever the forum allows. The front page and the forum's page show tags such as "Staff only" and "Read-only". A forum made staff-only later stops notifications to members who watched it or its topics.

## Subforums

Under **Admin → Categories & forums**, the list next to each forum says where it is: at the top of a category, or inside another forum of its category, to any depth. Choosing the top of another category moves the forum there with everything inside it. A forum cannot go inside itself or a forum inside it. A new forum gets the same choice within its category.

A forum's page lists its subforums above its topics, with their topics, posts, last post and a "New posts" mark; the front page lists the forums at the top of each category, with their subforums named under them. A forum's figures and its mark include what is in its subforums, at any depth, and **Mark forum read** marks them read too. Breadcrumbs show the way down, on a forum's page, a topic and a new topic.

Each subforum keeps its own [access](#who-may-read-and-post), groups and moderators: being able to read or moderate a forum says nothing about the forums inside it. A reader sees only the subforums they may read, and what is new in those; a subforum inside a forum they may not read shows under the nearest forum above it they may read, or at the top of its category.

Deleting a forum with subforums asks where they go: they take its place, by default, or go inside another forum of its category. Its topics are deleted with it, as before; deleting a category deletes every forum in it. [Moving from phpBB or SMF](importing.md) keeps forums inside forums. Addresses of forums and topics do not change.

## Forums that are links

A forum can instead be a link, to the forum's chat, a wiki, an old archive or a page of this forum: under **Admin → Categories & forums**, give it an address, `https://…` or `http://…`, or a path on this forum such as `/members`, in ASCII (other letters percent-encoded, as browsers copy them). It shows in the forum list like a forum, marked **Link**, with how many times it was followed in place of its topics and posts; following it counts once and goes to the address. Who may see it is set as for a forum, groups too.

A link holds nothing: no topics, moderators, watches, rules or subforums. It is left out of search, New posts, the sitemap and the lists of forums a topic can move to or be split into. Only a forum with no topics, deleted ones or ones waiting for a moderator too, and no subforums can become a link, and it then loses its moderators and watches; emptying the address makes it a forum again, and its count starts over. A link may sit inside a forum, named under it like a subforum. phpBB's links and SMF's redirect boards come over as such ([Moving from phpBB or SMF](importing.md)).

## Groups

Administrators make groups under **Admin → Groups** (or with [`rustbb group`](command-line.md#commands-and-options)): a name, a description for themselves, and whether others see it on its members' profiles. Members are added and taken out on the group's page, by username. A member always sees their own groups on their profile.

A group opens forums and nothing else: choose **Staff and the groups named** for a forum and name its groups, separated by commas. Its members then read the forum and post in it as its post setting allows; everyone else, members and visitors alike, finds it as they find a staff-only forum, which it stays: not listed, "Not found", not in search, feeds, the sitemap or anyone else's notifications. The front page tags it with its groups ("For Club"). Taking a member out of a group shuts them out at their next page; their waiting posts there are no longer approved. Groups make nobody a moderator. Changes to groups and to a forum's groups are in [the log](#the-log); deleting a group leaves its forums for staff and their other groups.

A forum imported from phpBB or SMF brings the groups that could read it there, with their members ([Importing](importing.md#what-comes-over)).

## Reports

Signed-in members can report someone else's post with **Report**, saying what is wrong with it. The report goes to the moderators of that forum (and the moderators everywhere), with the member's username; the post's author does not see it. A member can report a post once.

Moderators see **Reports (N)** in the header while posts wait, and the queue at `/mod/reports` (also linked from Admin). For each reported post: its text, who reported it and why, and two ways out:

- **Dismiss: nothing wrong** closes its reports.
- Deleting the post (on the post itself; the topic, for a topic's first post) closes them too.

Moderators who sign in with Telegram also get a message from the bot about each new report, and each [post that waits](#first-posts-that-wait-for-a-moderator), unless they turn that off under **Settings → Notifications**. See [Telegram](telegram.md#notifications).

Reported [private messages](#private-messages) go to the moderators everywhere and the administrators only, not to forum moderators, in a section of the same queue: the reported message, up to five before it in the conversation, and who reported it and why. Nothing else of the conversation is shown. **Dismiss** closes their reports; messages cannot be deleted, so for abuse, ban the sender under **Admin → Users**.

## Warnings

A forum's moderators have **Warn** among a post's tools: it asks why, and the member is shown that, as written. They hear of it by the bot or email, as they get other notifications (a warning cannot be turned off), and every page shows them a notice until they read it under **Settings → Warnings**. They are not shown who warned them: the forum's moderators warn, not one of them.

On the member's profile, moderators see the warnings given in the forums they moderate (moderators everywhere see all), with the post, who gave each and when, and **Withdraw**. A withdrawn warning stays on the record, marked, and no longer shows the member a notice. Nobody else sees warnings. Moderators and administrators cannot be warned, nor can a forum's own moderators in that forum. [The log](#the-log) records each warning and each one withdrawn; the member's data export lists theirs, and deleting the account deletes them. [Moving from phpBB or SMF](importing.md) brings the warnings given there, already seen.

## Notes on members

On a member's profile, the forum's moderators (of any forum, or of every one) and administrators keep notes about the member for each other: why they were warned, an account they also use, what was agreed with them. **Notes and warnings** lists the notes, up to 1,000 characters each in Markdown, with who wrote each and when, newest first together with the warnings the viewer sees. Notes are not about oneself: nobody has them on their own profile. The member never sees notes about them on the forum, and neither does anyone else; their data export lists them, without who wrote them, as it lists warnings. A note is deleted by whoever wrote it or by an administrator; [the log](#the-log) records each note written and deleted, with its start, though not for the moderator it is about. Deleting the account deletes the notes about it; notes a moderator wrote stay when the moderator's account goes. [Moving from phpBB](importing.md) brings its moderators' notes on members.

## Time out from posting

Between a warning and a ban, moderators of every forum and administrators can stop a member posting for 1 to 30 days, with a reason, from the member's profile (**Time out from posting**), or on the server with [`rustbb user timeout`](command-line.md#commands-and-options). The member still signs in and reads, but cannot post, reply, start topics or conversations, react, vote, add polls or edit their posts until it ends; every page tells them until when and why, and not who gave it. Their posts that wait for a moderator are not approved meanwhile.

It ends by itself, or earlier with **End time out** on the profile or under **Admin → Bans**, which lists the time outs in force next to the bans. Moderators and administrators cannot be timed out, nor can a forum's moderators; a banned member is banned already. [The log](#the-log) records each time out and each one ended early; the member's data export shows one in force.

## Splitting and merging topics

When a discussion wanders off, a moderator can move posts out of a topic, and join two topics about the same thing. Both work in the forums they moderate, on both sides, and both are in [the log](#the-log). Posts always keep their numbers, their addresses (`/p/123`), their reactions, images, files and reports, and they are shown in the order they were written: a post moved into an older topic takes its place among that topic's posts.

**Split**, at the top of a topic, lists its posts a page at a time, each with a checkbox; the first post stays, so a topic never loses its opening post. The ticked posts go into a new topic, with a title and a forum, or into another topic, named by its number, its address or the address of a post in it. A new topic is started by the author of its first post, and whoever watched the old topic watches the new one too. Members' read marks come along, so nothing turns new or is hidden; moving posts into another topic leaves it read only as far as the lower of each member's two marks. A topic's poll stays with it.

**Merge** takes the topic's other topic, by number or address, and shows both before anything happens. The topic's posts go into the other one, which keeps its title; its poll comes along, unless both have one (delete one first). Its watchers watch the other topic, and members' read marks become the lower of the two, so posts they have not seen show as new. The merged topic is gone, but its addresses, `/t/12`, `/t/12/title`, its first unread post and its feeds, redirect permanently to the other topic, also after that one is merged in turn. Deleting the topic they lead to ends the redirects. Nobody gets a bot message about a split or a merge.

## Deleted topics

A topic a moderator deletes is hidden, not erased: from its forum, the front page's counts, search, feeds, New posts, Unanswered, profiles and bookmarks, and its address answers "Not found" to everyone else. Its posts go with it, and reports of them are closed. Its forum's moderators find it under **Reports → Deleted topics**, with who deleted it, when, and how many posts went with it, and can still open it to read. Nothing in it changes meanwhile: no replies, votes, edits or reactions.

**Restore**, on that list or on the topic, puts it back where it was, at the same address, with its posts, poll, votes and bookmarks; a post deleted on its own before stays deleted. After 30 days a deleted topic goes for good, with its posts and files, checked every hour. Deleting both are in [the log](#the-log).

Some deletions are for good at once, as before: a member deleting their own topic that has no replies, [removing a spammer](#removing-a-spammer), deleting an account with "erase my posts", and deleting the forum or category it is in.

## Announcements

Moderators of every forum can **Pin everywhere** a topic, from its page: it then heads the front page, under **Announcements**, and every other forum's page, above the topics pinned there, and its own forum's list, marked "Announcement". Each reader sees it only if they may read the forum it is in, so an announcement in a staff-only forum is for staff. **Unpin** ends it, and its pin in its own forum, which a forum's own moderators cannot do. Both are in [the log](#the-log). A forum's moderators can still pin a topic in their forum alone, as before.

## Search

The search box in the header, and the page it leads to (`/search`), find topics by their titles and posts by their words, among what the searcher may read. Every word must appear, a word also finds the words it starts, and "words in quotes" are found together. It can be narrowed to a forum, to posts **written by** a member, to **titles only**, and to the last day, week, month or year, and ordered best or newest first. With a member's name and no words, it lists all their posts (or, with titles only, the topics they started), newest first: a profile's **All posts** link leads there. It looks at the newest thousand matches of the words; a search that finds more says so and should be narrowed.

## Many topics at once

A forum's moderators see a box beside each topic on its page. Tick the topics, then **Lock**, **Unlock**, **Pin**, **Unpin**, **Move** or **Delete** under the list: a page names the ticked topics and asks once (where to, for **Move**, among the forums you moderate), and **Confirm** acts on each of them as if done alone, each in [the log](#the-log). Deleted topics can be [restored](#deleted-topics) as ever. Up to 100 topics at a time, of that forum only; it works without JavaScript. **Unpin** leaves a topic [pinned everywhere](#announcements) alone unless you moderate every forum.

## Edit history

When a post is edited, its earlier text is kept. The post's author and the forum's moderators see **history** next to "edited", with every version, newest first. Other members only see that the post was edited, and when.

Whoever edits a post can say why, under **Reason for editing**: one line of up to 255 characters, which may be left empty. Everyone who reads the post sees the last edit's reason after "edited"; the history shows each version's. A moderator editing someone else's post says why the same way, and [the log](#the-log) keeps it with the edit. [Moving from phpBB or SMF](importing.md) brings the reasons phpBB and SMF 2.1 kept for the last edit.

A deleted post stays for the forum's moderators, marked "[deleted]", with who deleted it and when, also in its history. Its author only sees, in the history, that it is gone, not who deleted it.

### How long a post can be edited

By default members can edit their posts at any time, so they can rewrite what others have already quoted and answered. **Admin → Settings, Time for editing posts** sets how many minutes after posting members may still edit their posts (up to a year, 525,600 minutes; 0, the default, is no limit). After that the post has no **Edit** for its author, and a form opened before the time ran out shows what was typed, to copy, without saving it. A topic's poll is part of its first post: its author changes it only while they could still edit that post. Deleting a post or a poll is not affected. Members edit their posts only where they may still reply, so not in a forum whose posting is for staff.

A moderator can also lock a single post against its author's edits with **Lock editing** on the post, and undo it with **Unlock editing**. The author and moderators see "editing locked" on the post; others see nothing. Either way the forum's moderators can still edit the post, and [the log](#the-log) records each lock and unlock. [Moving from phpBB or SMF](importing.md) brings phpBB's `edit_time` and its locked posts, and SMF's `edit_disable_time`.

## Spoilers

Text between `>!` and `!<` stays hidden until a reader clicks or taps it, or reaches it with the keyboard: `The killer is >!the butler!<.` A quote whose first line starts `>!` hides as a whole behind **Spoiler**, which opens it:

```
>! The butler did it,
>! with the candlestick.
```

A line of `>!` alone, followed by lines starting `>`, hides anything a quote can hold, lists and code included. To give it a title of your own, write `<details><summary>Title</summary>`, a blank line, what it hides, a blank line, and `</details>`. None of this needs JavaScript. **Quote** keeps a post's spoilers hidden in the quote.

Where a spoiler cannot hide, it says "[Spoiler]" instead: in search results, feeds, link previews and the excerpts other pages show; notifications never carry a post's text. Search still finds a post by what its spoilers hide, and their mentions still notify. Code, `\>!` and `!\<` write the marks as text. Private messages, profiles and signatures take spoilers too.

## Images and files

A post can have up to four attachments, each up to `RUSTBB_UPLOAD_MAX_MB` ([Configuration](configuration.md)). Images (PNG, JPEG, GIF, WebP) are shown under the post, decoded and encoded again, so where a photo was taken and the camera's details are gone. Other files are listed under the post with their names and sizes, and kept as they came, to download:

| Kind | Types |
| --- | --- |
| Documents | PDF, Word (`.doc`, `.docx`), Excel (`.xls`, `.xlsx`), PowerPoint (`.ppt`, `.pptx`), OpenDocument (`.odt`, `.ods`, `.odp`), RTF, EPUB, DjVu |
| Text | `.txt`, `.md`, `.csv`, `.log` |
| Archives | `.zip`, `.7z`, `.rar`, `.gz`, `.tgz`, `.bz2`, `.xz`, `.tar` |

An attachment can stand in the post's text instead: `![text](attachment:2)` shows the second, in the order they were added, where it is written, at its size, and opens it when clicked; it is then not shown again under the post. Another file is a link there, and still listed. **Insert** by each attachment in the edit form, or by each file just chosen in any form, writes it at the cursor. Removing an attachment renumbers the text: the ones after it move up, and where the text showed the one removed, nothing shows. Feeds link to them in the text.

A file must begin as its type does: a page renamed to `.pdf` is refused. Web pages, SVG, scripts and programs are never taken. RustBB does not look inside documents and archives, so it cannot tell a harmful one; members open them as they would any download. A file is offered only to those who may read its post, and goes when it is removed from the post or the post is erased.

### Images from other sites

An image from another site in a post or a private message, written `![text](https://…)` or brought by an importer from `[img]`, is shown in the text, fetched by the forum rather than by the reader's browser: the other site learns neither who reads nor which page. The forum fetches it the first time a page asks for it, and only:

- over HTTP or HTTPS, on ports 80 and 443, from addresses on the public internet, never the server itself or a private network, checked again after each of up to five redirects, and without a proxy;
- up to `RUSTBB_UPLOAD_MAX_MB` (5 MB when uploads are off);
- if it is a PNG, JPEG, GIF or WebP image, which is decoded and encoded again as uploads are: never SVG, and never anything else.

Pages ask the forum for the image by an address it signed, so the forum fetches only what its own pages showed. What it fetched is kept in `remote/` in `RUSTBB_UPLOADS_PATH`, which backups leave out, up to `RUSTBB_REMOTE_IMAGES_MB` ([Configuration](configuration.md)), the least recently shown going first; one that went is fetched again when shown. An image that cannot be fetched stays a link and is not tried again for a day. Signatures, feeds, emails and the bot keep links. Administrators turn this off under **Admin → Settings → Show images from other sites**: images are links again.

## Reactions

Under each post, signed-in members can react with 👍 Like, ❤️ Love, 😂 Funny, 😮 Wow, 😢 Sad or 👎 Dislike: each of them once, and a second press takes it back. **React** shows all six. Anyone who may read the forum may react, also where they may not reply and in locked topics, but not to their own posts and not while banned. A ban keeps the reactions a member left. Reactions do not send bot notifications.

Visitors see how many left each reaction. Signed-in members also see who: the names are in each button's description, and **Who reacted** lists them all. On that list the forum's moderators can **Remove** a member's reaction, which the log records. Reactions to a deleted post are hidden with it.

## Sorting a forum's topics

Above a forum's topics, **Sort by** lists them by their last post (the default), by when each was started, by replies, by views or by title, **Descending** or **Ascending**: titles from A unless asked otherwise, the rest from the newest or the most. **Topics from** shows only the topics with a post in the last day, week, month or year. Pinned topics stay on top, sorted the same way, and are shown however far back the list goes. The choice is in the page's address (`/f/1/talk?sort=views&since=month`), so its pages, the back button and a link to it keep it, and nothing is stored; search engines are pointed to the forum's own list, and asked not to index the sorted ones. Titles are sorted without regard to case in Latin letters only, so in other alphabets capitals come first.

## New posts and unanswered topics

**New posts** in the header lists, at `/new`, every topic with posts the member has not read, in all the forums they may read, the newest post first, 25 to a page. Each shows its forum, and its **New** mark opens the first unread post; **Mark all read** there marks everything read and comes back to the page. What a member writes is read already.

**Unanswered**, on the front page and at `/unanswered`, lists open topics nobody has replied to yet, newest first, for visitors too. A locked topic is not on it; a topic whose replies were all deleted is, until someone answers again.

Both pages show only forums the reader may read, and leave out topics started by members they block.

## How often a topic is read

A forum's topic list has a **Views** column beside **Replies**, and a topic's page says how many times it was read. A view counts once an hour for each member, and for each visitor's network (an IPv6 address by its /64); the topic's author, an administrator [viewing the forum as a member](#viewing-the-forum-as-a-member), and programs that say they are crawlers count nothing. The counts are kept in memory and written to the database every minute and when the server stops, so a crash loses at most a minute's views; nothing records who read what ([Privacy](privacy.md)). A topic merged into another brings its views. [Moving from phpBB or SMF](importing.md) brings each topic's views.

## Bookmarks

Signed-in members keep posts to come back to with **Bookmark** above a post; pressed again (**Bookmarked**), it takes the bookmark back. **Bookmarks** in the header lists them at `/bookmarks`, newest first, with each post's topic, forum, author and the start of its text, and a **Note** of up to 200 characters for each. Nobody else sees a member's bookmarks, moderators and administrators included.

The list shows only posts the member may read now: a bookmark in a forum that becomes staff-only, or that they leave the group of, is hidden, and comes back if they may read it again. A deleted post drops off the list. Bookmarks are in the member's data export, and deleting the account deletes them. [Moving from phpBB](importing.md) brings its bookmarked topics, as bookmarks of their first posts.

## Drafts

What a member types into a reply, a new topic or a new private message is kept on the server as a draft, one for each place: the reply box of each topic, the new topic form of each forum, and the new private message form. In the browser it is saved a few seconds after they stop typing, and the form says when; without a script, **Save draft** saves it. Coming back to the form fills it in again, and **Your drafts** (`/drafts`, also under **Settings**) lists them all, newest first, to go on writing or delete.

A draft keeps the text, and a new topic's title, but not attached files or a poll; the forms say so. Posting clears it. A draft nobody touches for 90 days is deleted, and so is one whose topic or forum is gone. A draft for a forum the member can no longer read is left off the list. Nobody else sees a member's drafts. They are in the member's data export, and deleting the account deletes them.

## Polls

Whoever starts a topic can add a poll to it on the New topic form, under **Add a poll**: a question, 2 to 10 options (one a line), how many options each member may choose (1, or up to all of them), and how many days it stays open (up to 90, or 0 for no end). The poll appears above the topic's posts, and the forum's list marks the topic **Poll**. Moderators can add a poll to a topic that has none, with **Add a poll** at the top of the topic.

Members who may reply in the forum vote, the poll's author too; voting stops when the topic is locked, and in forums where members may not reply. They can change or withdraw their vote until the poll closes. Votes are anonymous: everyone, moderators too, sees only how many chose each option, and only after voting, when they cannot vote, or once the poll has closed. Visitors see the counts once it closes.

Until someone votes, the poll's author and the forum's moderators can change it, or delete it; its author only while the topic is not locked, as with their posts, and they cannot delete a topic whose poll has others' votes. After that it stays as it is: its author (in a topic that is not locked) and the moderators can close it early, and only moderators can delete it. The log records what moderators do to other members' polls.

## Notifications

The bell in the header shows how many notifications are new, and opens the member's list at `/notifications`, newest first. It needs no Telegram account and no email address: a member who signed in with a passkey and gave no address hears of what concerns them here. The list has:

- replies to their topics, and mentions of them as `@username`;
- replies in topics they watch, and new topics in forums they watch;
- private messages, saying who wrote but not what;
- for moderators, reports of posts in the forums they moderate, and [posts that wait for them](#first-posts-that-wait-for-a-moderator); for moderators everywhere and administrators, reports of private messages too.

News of one topic is one line while it is unread ("3 new replies to your topic …, the first by …"), which comes back to the top with each new reply, as an [email](email.md) or a bot message joins a waiting one; so is news of one conversation. Opening a line goes to the first post it is about, or the conversation, and marks it read; reading the conversation does too. **Mark all read** clears the count. The switches under **Settings → Notifications** choose what is kept, for the bell as for Telegram and email, and the **Watch** buttons are there on every forum.

What the member may no longer read is left out of the list and the count: a topic deleted or in a forum closed to them, a deleted post (the line then counts from the next one), news from someone they [block](#private-messages), a conversation they left, a report or waiting post they no longer moderate. A waiting post's line goes once it is approved or deleted. Lines are kept 90 days after their last news, at most 500 a member; they are in the member's data export, and deleting the account deletes them.

### Messages to every member

Under **Admin → Message members**, an administrator writes a subject and a message, in Markdown as a post, and sends it to every member, or to the members of one [group](#groups). Each sees it under the bell, which opens it at `/broadcasts/ID`, and gets it by Telegram, email or in the browser the way they get notifications, at once and never in a daily digest; Telegram and email carry its first 3000 characters and a link. A member who unticks **Messages from the administrators to every member** under **Settings → Notifications** still sees it under the bell. Banned and deleted members get nothing, nor does the sender. A message cannot be taken back. The page lists what was sent, to whom and how many it reached, and [the log](#the-log) notes each with who sent it. [Moving from phpBB or SMF](importing.md) keeps who declined phpBB's mass email or SMF's newsletters.

### Notifications in the browser

Under **Settings → Notifications**, **Notify this browser** asks the browser for permission and then has the forum send it what the bot or email would: replies, mentions, watched topics and forums, private messages, and for moderators reports and waiting posts, as the switches above choose, whether or not the forum has a bot or a mail server, and whatever **Send them by** says. Each shows the forum's name and the line of news; a click opens the post or conversation. A member adds up to ten browsers or phones, each listed there with **Remove**. A browser gets them while it is signed in: signing out there, or ending its session under **Settings → Sessions**, stops them, and after signing in again the member presses the button again. Firefox, Chrome, Edge, Opera and Safari can do this, on computers and on Android; the button does not show in a browser that cannot, which says so. Safari on an iPhone or iPad takes push only for a site added to the Home Screen: add the forum there (Share, then Add to Home Screen), open it from there, and press the button in its Settings ([the forum as an app](configuration.md#the-forum-as-an-app)).

What is sent is encrypted for that browser and signed with the forum's own key, made the first time a member asks, and goes through the push service the browser's maker runs, which sees only that something was sent ([Privacy](privacy.md#not-in-the-database)). A browser whose push service says the subscription is gone (its member turned notifications off there, say) is removed at the next notification. The service worker that shows them is `/sw.js`.

## Live updates

Pages keep themselves up to date while they are open, in browsers with JavaScript. On a topic's last page, replies posted since it opened show as a button under the posts, **2 new replies: show them**, which adds them to the page; nothing moves until it is pressed, and screen readers announce the count. The header's bell and its counts of unread messages and open reports change as they do. Without JavaScript, or with [live updates](deployment.md#live-updates) off, loading a page again shows the same.

## Private messages

Members write to each other in private conversations, one for each pair of members: with **Send a message** on someone's profile, **New message** under **Messages** in the header, or in a conversation they have. Several usernames, separated by commas, in **New message** start a conversation of several, with a title, of up to ten members counting its starter. The header shows **Messages (N new)** while conversations have unread messages. Messages use the same Markdown as posts, without images, and mentions in them notify nobody.

Starting a conversation takes a first post on the forum, and a member can start at most five an hour; moderators, forum moderators and administrators are spared both. Messages cannot be edited or deleted once sent. **Remove from my list** hides a conversation; a new message brings it back with what came before, and once both members have removed it, it is deleted, unless a report of it is open.

In a conversation of several, any member writes, and can **Add a member**, up to ten, whom they could start a conversation with and who takes messages from everyone in it: neither the newcomer nor any member may block the other, and whoever takes messages from friends only must have the other for a friend. If someone does not fit, they are only told that this member and someone in the conversation "do not take messages from each other". The new member reads what is written after they join, not before, and can report only that. **Leave** takes a member out; only the others can bring them back, and once nobody is left, it is deleted, unless a report of it is open. Each member is notified of new messages as in a pair's conversation, but not of messages by someone they block; a member who blocks someone already in the conversation sees their messages folded, as posts are, and can leave.

A member who does not want someone's messages blocks them, on the profile or in the conversation: neither can write to the other, and the blocked member is only told that the other "does not take messages from you", the same as when someone takes private messages from nobody, or from friends only and they are not one, under **Settings → Private messages**. That page also lists whom they blocked.

## Friends

A member calls someone a friend with **Add friend** on their profile, and lists and removes friends under **Settings → Friends**. Only they see whom they call a friend: their friends come first in **Who is online** for them, marked "friend", and under **Settings → Private messages** they can take private messages from everyone, from friends only, or from nobody. A friend is not told. Deleting an account takes it out of every list.

Blocking someone also hides their posts from the one who blocks them: on a topic's page each of their posts is folded to one line, "A post by NAME, whom you block", with **Show** to read it there; their topics are marked "By someone you block" in the forum's list; and their replies, mentions, posts in watched topics and new topics in watched forums notify nobody who blocks them. Quotes of them in others' posts are left as they are. Moderators see every post as it is in the forums they moderate, and still hear of every report. Unblocking shows everything again.

Nobody else reads conversations, moderators and administrators included, except a message one of their members reports, as above. The operator of the server can read the database, as with everything else; [Privacy](privacy.md) says what is kept.

## New members

Until a new member has been here a day and written two posts, their posts and bio cannot hold links, images or other files, and they can start private conversations only with moderators and administrators. Each refusal says why and when it ends, and keeps what they wrote in the form. Links within the forum, such as `/t/12`, and mentions are fine. **Admin → Settings** sets the days and posts (up to 90 and 50); 0 and 0 turn the limits off.

Moderators everywhere see where a member stands on their profile, with **Trust**, which lifts the limits at once, and **Take trust away**, which puts them back until a moderator trusts the member again, however long they have been here. Both go to [the log](#the-log). Moderators, forum moderators and administrators are never limited. Members who were there before the upgrade that brought these limits start trusted, and so do imported members who had posted on the old forum.

## Censored words

Administrators list words the forum does not show under **Admin → Settings → Censored words**, one a line, at most 500: `darn` shows as asterisks, one for each letter, and `heck = h*ck` as what follows the `=`. A word matches whole and without regard to upper or lower case, so `darn` covers "Darn" but not "darned"; `*` stands for any letters, as in phpBB, so `darn*` covers "darned" and `*darn*` "adarnable". A line with a space is not one word and is refused.

The words are replaced where text is shown: posts (code and a link's text too, not its address), topic titles in every list, poll questions and options, private messages, "About me", search results, feeds, link previews, the edit history, the moderators' queues and reports, and the bot's and email notifications. What was written is kept: its author sees it when editing, and changing or emptying the list changes every page at once. Search still finds a post by what was written, and shows it censored. Usernames, and the names of forums and groups, are not censored. [Moving from phpBB or SMF](importing.md) brings the forum's list.

## Ranks

Under **Admin → Ranks**, administrators make the titles members carry. A rank by posts comes with a number of posts: "Newcomer" from 0 and "Regular" from 100 give every member one or the other, counting the posts of theirs that are not deleted. A **Special** rank comes with no number of posts: administrators give it to a member under **Admin → Users**, where it takes the place of the rank by posts, and the [log](#the-log) records it. Each rank may have a small image, kept up to 240 by 60 pixels, uploaded as avatars are. At most 100 ranks, and no two by the same number of posts.

A member's rank shows under their name beside each post and on their profile; staff keep their role's label beside it. Without ranks, members show only their role, as before. Deleting a rank takes it from the members who had it as their special rank: they go by their posts again. [Moving from phpBB or SMF](importing.md) brings phpBB's ranks, with members' special ranks, and SMF's post-count groups, as ranks by posts; their images stay behind.


## Profile fields

Under **Admin → Profile fields**, administrators add fields of their own to members' profiles: text, a link, a number, or a choice among up to 30 they list. Members fill them in under **Settings → Profile fields**; profiles show the ones filled in, and a field marked **Shown beside posts too** shows beside each of the member's posts. A **required** field must be filled in before a member's first topic or reply, whichever way they joined; until then, posting says which fields are missing. A required link is asked for only once the member is trusted, since they cannot add one before. Values cannot hold control characters or ones that show nothing or turn the text around. Links are shown with `nofollow`, and a new member can add one only once [trusted](#new-members), as in "About me"; a member timed out from posting cannot change theirs. A field's kind stays as it was made; taking a choice away removes it from the members who had it, and deleting a field deletes every member's value. At most 30 fields, with names and choices of up to 50 characters and values of up to 200.
## Display names

Members choose what the forum calls them under **Settings → Profile**: a display name of up to 32 characters, in any letters, with spaces. Pages, feeds, bot messages and email show it wherever they name the member; their username stays what profile links (`/u/username`), @mentions and signing in use, and their profile shows it under the display name. Left empty, the member goes by their username. Search by author and **New message** take either name.

No two members go by one name: a display name may not be another member's display name or username, compared without case, spaces, `_`, `.` or `-`, in compatibility form (fullwidth and mathematical letters as plain ones), with Cyrillic and Greek letters that look like Latin ones taken as those (so `Неbi` with a Cyrillic `Н` is `Hebi`), and with `i`, `l` and `1`, and `0` and `o`, taken as one (so `lvan` is `Ivan`). A new username may not be someone's display name either. Invisible and control characters and `@` are refused, and a name needs at least one letter or digit. A [new member](#new-members)'s name cannot be a link or a web address until they are trusted. A member [timed out from posting](#time-out-from-posting) cannot change theirs. [Moving from phpBB or SMF](importing.md) gives each account the name it had there as its display name, while the username may be that name in Latin letters.

## Signatures

Members write a signature under **Settings → Profile**: up to 300 characters and three lines (blank lines between paragraphs aside), in Markdown without headings; an image there is a link to it. It is shown under each of their posts in topics, not in private messages, feeds or link previews. Members who would rather not see them untick **Show signatures under posts** there; visitors see them. A member [timed out from posting](#time-out-from-posting) cannot change theirs, and a [new member](#new-members) cannot put a link in it.

A forum's moderators see **Clear signature** under the signature of a member they could [warn](#warnings), on that member's posts in their forums. It empties the signature, which goes from all their posts, and [the log](#the-log) keeps what it said. The member can write a new one. [Moving from phpBB or SMF](importing.md) brings signatures as signatures, cut to fit.

## First posts that wait for a moderator

**Admin → Settings, First posts that wait for a moderator** holds up to that many of a [new member](#new-members)'s first posts (1 to 5; 0, the default, holds none). A held topic or reply is shown only to its author, marked **Waiting**, on the forum or topic it is for, and to the forum's moderators, under **Waiting for a moderator** at the top of Reports, where the header's count includes it. **Approve** puts it in the forum as if just written, with its notifications, and trusts the member, so their next posts go straight through; **Delete** drops it; moderators everywhere also have **Remove as spammer**. Both go to [the log](#the-log). Until then nothing else sees it: no topic list, count, search, feed or unread mark, and no notification but to moderators. They hear of it as of a report: by the bot or by email, unless they turned report messages off under **Settings → Notifications**, with the topic's title and a link to the queue, but not the post itself, which may well be spam ([Telegram](telegram.md#notifications)). A post approved or deleted before its message goes sends none.

A member whose trust a moderator took away is refused links, images and files, and their posts wait like a new member's. Removing a spammer or deleting an account drops their waiting posts. The phpBB and SMF importers bring posts that waited for approval on the old forum over as waiting ([Importing](importing.md)).

## Removing a spammer

Moderators everywhere and administrators see **Remove as spammer** on a member's profile. A page first says what goes, then, in one step:

- the member is banned for good, and signed out; the account stays, so whatever they signed in with cannot sign up again;
- every topic they started goes, with the replies in it, and the text of their other posts is erased, as deleted by the moderator;
- the text of their private messages is erased, for the members who got them too;
- their polls, reactions, poll votes, bio and avatar go; notifications about what they wrote that have not gone out yet are dropped; and reports of what they wrote are closed.

Optionally, the addresses they signed in from (an IPv6 address by its /64) are banned for 30 days too, but never the moderator's own. Others may share an address, so leave this off for an address many people use. Moderators, forum moderators and administrators cannot be removed this way: change their role first. Nothing comes back by lifting the ban later. The [log](#the-log) gets one entry, with how many topics, posts and messages went.

On the server, `rustbb user purge <name>` does the same, with `--ban-addresses` for the addresses ([Command line](command-line.md)).

## Viewing the forum as a member

An administrator can see the forum as a member sees it, to help someone ("I don't see the reply button") or to check that a ban, a block or a forum moderator role works as meant. It is off until it is switched on from the server, so that someone who stole an administrator's browser session cannot turn it on:

```sh
rustbb settings set impersonation on
```

A running forum applies it within a minute. Admin → Users then has **View as** beside each member who is not an administrator and not banned. It opens the front page as that member, with a banner on every page and **Stop viewing** in it; the administrator's own session stays as it was. A view ends by itself after half an hour.

While viewing, nothing changes: every form but **Stop viewing** is refused, reading a topic leaves the member's unread markers alone, and their last sign-in stays as it was. Their private messages are listed without a word of them and do not open, their email address is hidden, and their data cannot be downloaded. Nobody can view the forum as an administrator. Starting and stopping go to [the log](#the-log). `rustbb settings set impersonation off` ends every view within a minute.

## The log

`/mod/log` (Reports → Moderation log, or Admin) lists what moderators and administrators did, newest first: locking, pinning (in a forum or everywhere), moving, deleting and restoring topics; editing and deleting other people's posts, and locking them against their authors' edits and unlocking them; dismissing reports (of posts and of private messages); removing reactions; clearing signatures; writing and deleting notes on members; giving special ranks; adding, changing, closing and deleting other members' polls; changing roles and forum moderators; banning members and addresses; making claim and recovery codes; trusting members and taking trust away; approving and deleting posts that waited; removing spammers; administrators viewing the forum as a member; and messages to every member. Moderators everywhere see all of it; forum moderators see their forums' entries.

An entry keeps who did it, what, when, and enough to read it later (a topic's title, a ban's reason) even after the topic or post is gone. Entries are kept as long as the forum; the [Privacy](privacy.md) page says what that means for members.

## On the command line

`rustbb user role <name> moderator` and `rustbb user ban` do what Admin → Users does; see [Command line](command-line.md). They are not in the log, which records what was done in the browser.
