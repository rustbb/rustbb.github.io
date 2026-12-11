# Changelog

What changed in each RustBB release, for the people who run a forum. Each
release says whether it migrates the database; a migrating release cannot be
rolled back without the backup taken before the upgrade.

A release tag `vX.Y.Z` needs a `## X.Y.Z` section here.

## 0.10.1

A security fix: one request could stop a forum (below). Does not migrate
the database: from 0.10.0, upgrade the package, the binary or the image,
and restart. From 0.9.2 or 0.8, read 0.10.0's section first, since 0.10.0
migrates.

- **serde_json** 1.0.154 to 1.0.157, for three advisories. One affects
  every published release, 0.8.0, 0.9.2 and 0.10.0: RUSTSEC-2026-0650, a
  stack overflow. A request of under 100 KB to passkey sign-in or sign-up,
  sent before signing in, stopped the forum. It works on any forum where
  passkeys can (served over HTTPS). systemd and Docker start the forum
  again, but the request can be sent again. Upgrade. RUSTSEC-2026-0649
  (a `RawValue` read from a map) and RUSTSEC-2026-0659 (map keys of type
  `bool`) don't reach RustBB's code, which does neither.
- The FreeBSD package repository holds only the newest release, as it has
  since 0.10.0 was published: with several, `pkg upgrade` kept a forum on
  0.9.2 rather than offer it 0.10.0. Each release keeps its packages as
  files.

## 0.10.0

Notifications on the forum, by email and by browser push; signing up with
a passkey and signing in by email; backups by the forum itself, off-site
too; member groups, subforums, display names, profile fields, signatures
and ranks; drafts, bookmarks, spoilers, files, and attachments where the
post puts them; warnings, time outs, notes on members, limits for new
members and posts that wait for a moderator; much more from phpBB and SMF,
SMF 1.1 included; and seven internal security reviews, whose findings are
fixed here. 0.9.2's dependency updates are in it too.

Migrates the database: migrations 0025 to 0063 from 0.9.2, and 0023 and
0024 before them from 0.8 (read 0.9.0's section too). Before migrating, the
forum writes a copy of the database beside it ([The automatic
backup](upgrading.md#the-automatic-backup)). That copy is the way back:
0.9.2 refuses the migrated database, so going back means putting the copy
in place and losing what was posted since ([Going
back](upgrading.md#going-back)).

### Security

The eighth internal security pass, over what came since the seventh: six
Low findings and two of Info, all fixed. A topic's poll changes only
while its author could still edit the first post, within the time for
editing and without a moderator's lock; an edit of attachments alone keeps
who edited the post before, and why, in its history; an import no longer
bans the addresses phpBB's founder, administrators and excluded accounts,
or SMF's administrators, last came from, nor an account phpBB excluded
from bans, and a phpBB exclusion such as `2a02*` keeps IPv6 addresses out
of the bans too; a member's data export leaves out why a post was edited
where they can no longer read it; sorted lists of a forum's topics ask not
to be indexed; a reason for an edit cannot turn the text after it around;
members edit their posts only where they may still reply; an edit that
changes only its reason is saved; and a phpBB exclusion from bans that had
ended no longer spares anyone. No migration. See [Security](security.md).

The seventh internal security pass, over what came since the sixth: eight
Low findings, all fixed (two as far as they go), and eighteen of Info,
thirteen fixed and the rest left knowingly. Sign-in links count a
mailbox once whatever its `+tag`, with a share for each network, so asking
from one network no longer locks its owner out; administrators no longer
see the address a member signs in with, nor a birthday the member hides
while viewing the forum as them; an import from a phpBB forum that showed
no birthdays keeps them hidden, and the box to show one's birthday starts
empty; a link counts once an hour for each member or network and not for
crawlers; members and visitors count topic views in rooms of their own,
an IPv6 visitor by their /48, and pages show the counts written each
minute; messages to members are in the log for administrators alone, go a
few batches at a time between other notifications, and fit Telegram
however written; only the images the forum writes itself show in posts.
No migration. See [Security](security.md).

The sixth internal security pass, over what came since the fifth: nine
Low findings and ten of Info, fifteen fixed, four left knowingly. A
browser gets push notifications only while it is signed in: signing out,
or ending a session under Sessions, stops them there (migration 0054). The
bell leaves out replies and messages by members one blocks, and what was
written in a conversation while one was away from it; the moderation log
no longer shows a moderator the notes about them; text a spoiler or
`<details>` hides no longer shows in link previews, search results or
feeds; imported spoilers inside bold, links, lists or tables stay hidden;
posts with many spoiler marks, and hostile dumps, no longer cost time
that grows with their square. See [Security](security.md).

A fifth internal security pass, over announcements, moderating many
topics, advanced search, conversations of several, display names,
friends, profile fields, the daily digest and what the importers bring of
them: three Medium, twelve Low and four Info findings fixed, each with a
test but one race, and listed in [Security](security.md#reviews). Display names
that look like another's are refused, and names taken already are
compared the new way; imported messages sent unseen (Bcc) are no longer
shown to the other recipients; and `--files` reads only plain files
inside the directory given. Migration 0049 (an index for topics by
author, and display names' keys folded again). New fuzz targets for
profile-field values and display names.

Security, from a second internal review of what came after 0.7.0 (the
details are in [Security](security.md#reviews)):

- New members' links are checked on what their text renders to as well,
  so links written another way (protocol-relative, with entities or
  escapes, by reference) no longer get past the limit.
- Administrators can no longer make a recovery code for another
  administrator in the browser (`rustbb user recover` still can), and a
  member's recovery code ends when they sign in.
- Backup copies and their directory are readable by the forum's own
  account only; they hold sessions and email addresses.
- Smaller fixes: the logo no longer brings back the view-as switch the
  server turned off; waiting replies follow their topic when it moves
  or merges; only moderators of every forum trust by approving; two
  moderators acting on one waiting post at once no longer publish it
  twice or after its deletion; confirmation emails are limited per
  address and per forum; email links' tokens stay out of the log; the
  sender's name is quoted; off-site transfers have time limits and no
  redirects, listings and fetched images are limited, and an endpoint
  with a user name is refused; a copy dated ahead of the clock no longer
  stops backups.
- Off-site copies are secret but not genuine: turn on versioning for the
  bucket ([Deployment](deployment.md#off-site-copies)).
- From a third internal review, of what Phases 12 to 14 added (the
  details are in [Security](security.md#reviews)): a merged topic's old
  address no longer leads into a forum the visitor cannot read; an
  administrator viewing as a member no longer sees their private message
  drafts; a timed-out member can no longer change "About me" or the
  avatar; the importers keep members their source refused out of group
  forums; data exports, open pages and the log no longer name topics
  their readers may not read; warnings follow their post; drafts are
  limited; a block stops notifications already queued; visitors count by
  network.
- From a fourth internal review, of what Phases 15 to 17 and the
  importers' accounts for names added (the details are in
  [Security](security.md#reviews)): a reply, split or merge racing a
  topic's deletion no longer leaves posts in it that search, files and
  bookmarks would show; data exports and drafts no longer name deleted
  topics; censored words also apply to raw HTML, `title` attributes and
  words split by invisible characters, and a long list costs less; a
  signature stays as tall as its three lines, and a horizontal rule
  takes no size; rank images are served; a draft's topic title is
  censored; clearing a signature and moving forums check again under
  the lock; the importers refuse forums nested in a loop, make no
  account for a name whose posts were all deleted there, and always find
  a free name; claim codes are in the moderation log, and an imported
  administrator's is made on the server only (`rustbb user claim`).
- One dependency fewer: chrono, now unmaintained (RUSTSEC-2026-0543), is
  replaced by a few lines of RustBB's own for its dates, all in UTC.
  Dates read and write as before.

An advisory acknowledged rather than fixed:

- RustBB still bundles SQLite 3.51.3, which has CVE-2026-119375
  (RUSTSEC-2026-0459): reading a database together with a crafted `-wal`
  file can return stale memory. The fixed SQLite 3.54 needs an sqlx
  release that is not out yet; RustBB will take it when it is. RustBB
  opens only its own database, so a forum is exposed only if someone
  else could write the database's directory, and then they could change
  the database anyway.

### Signing in and members

Signing up with a passkey, and recovery codes:

- With **Allow sign-up with a passkey alone** on under **Admin →
  Settings** (off by default), newcomers sign up with a passkey and a
  username, without a Telegram, GitHub or other account. The registration
  mode still applies: an invitation code anyone may use in `INVITE` mode,
  nobody in `CLOSED`; and at most three sign-ups an hour come from one
  network. See [Signing up with a
  passkey](sign-in.md#signing-up-with-a-passkey).
- Administrators make a recovery code for a member who has lost their way
  to sign in, such as their only passkey: the **Recovery code** button
  under **Admin → Users**, or `rustbb user recover <username>`. It works
  once, for 7 days, and the moderation log records it. The member enters
  it under **Have a code from an administrator?** on the login page and
  makes a new passkey, or on the registration page after signing in
  another way (migration 0025 adds the code's kind to the claim codes'
  table). See [Recovery codes](sign-in.md#recovery-codes).
- Claim codes for imported accounts can now be used the same way, with a
  passkey from the login page. The registration page's **Had an account
  on the old forum?** is now **Have a code from an administrator?**, for
  both kinds of code.
- **Settings → Sign-in** asks members with a single way to sign in to add
  a second.

Signing in by email: where the forum sends email and an administrator
allows it (**Admin → Settings**, or `rustbb settings set email-signin
on`), the login page sends a link that signs in once, within 15 minutes,
in the browser that asked; an address nobody has joins, with the rules
and an invitation code as for the other ways in. Members add email as a
way in under **Settings → Sign-in**, and it then gets their
notifications. The page says the same whether or not an address has an
account, and links are limited per network, per address and for the
forum. Migration 0058. See [Sign-in](sign-in.md#signing-in-by-email).

The forum's rules: administrators write them in Markdown under **Admin →
Settings**; they are shown at `/rules` with the date they last changed,
and every page's footer links to them. Whoever joins while there are
rules, by passkey or through a sign-in provider, is shown them and
accepts them first, and when they did is kept, in their data export too.
Each forum can add rules of its own under **Admin → Categories &
forums**, shown above its topics and on its **New topic** page, and
importing from phpBB brings them. Migration 0055. See
[Configuration](configuration.md#the-forums-rules).

Display names: members choose what the forum calls them under
**Settings → Profile**, in any letters, and pages, feeds, bot messages
and email show it; the username stays in profile links, @mentions and
sign-in. No two members go by one name, look-alike letters included.
`rustbb import phpbb` and `rustbb import smf` give each account the name
it had there, so a member renamed `Ivan_Petrov` still shows as
`Иван Петров`. Migration 0045. See
[Moderation](moderation.md#display-names).

Profile fields: under **Admin → Profile fields**, fields of text, a link,
a number or a choice that members fill in under Settings and profiles
show, beside posts too if asked; a required field is filled in before a
member's first topic or reply. The importers bring phpBB's custom
profile fields and SMF's custom fields with members' values. Migration
0047. See [Moderation](moderation.md#profile-fields).

Friends: **Add friend** on a profile, a list under **Settings →
Friends**, friends first in who is online, and private messages from
everyone, friends only or nobody under **Settings → Private messages**.
Only the member sees whom they call a friend. The importers bring
phpBB's friends and SMF's buddy lists, and an SMF member who took
messages only from buddies takes them from friends only, instead of
none. Migration 0046. See [Moderation](moderation.md#friends).

Statistics and birthdays: the front page ends with the forum's
statistics (posts, topics, members, and the newest member where it shows
who is online) and today's birthdays. Members give a birthday under
**Settings → Profile**, with or without the year, shown on their profile
and on the front page only if they choose; it is in their data export.
Importing from phpBB or SMF brings members' birthdays. Migration 0057.
See [Configuration](configuration.md#members-and-who-is-online).

The member list and who is online: `/members`, linked in the header,
lists the members by name, newest first or by number of posts, and finds
them by part of their name. The front page shows who was here in the last
15 minutes, members by name and visitors as a count; a member can leave
themselves out under **Settings**. Members see both, visitors only if
**Admin → Settings** says so. phpBB's and SMF's member list addresses
redirect to it. Migration 0033 adds the member's choice
([Configuration](configuration.md#members-and-who-is-online)).

Member groups: administrators make groups under **Admin → Groups** (or
with `rustbb group`) and put members in them, and a forum can be for
**Staff and the groups named**: its groups' members read it and post as
its post setting allows, and everyone else finds it as they find a
staff-only forum, everywhere. A member sees their groups on their
profile, others only the groups shown. Groups make nobody a moderator.
Migration 0032 adds the groups ([Moderation](moderation.md#groups)).
The phpBB and SMF importers bring the groups that could read a forum
closed to members (phpBB's groups an administrator made, SMF's
membergroups, not those that go by post count), with their members, and
such forums are for those groups instead of staff only. Posts that waited
for approval now come with their attached files
([Importing](importing.md#what-comes-over)).

### Posts and topics

Sorting a forum's topics: above a forum's topic list, readers sort it by
the last post, when each topic was started, replies, views or title,
either way, and show only topics with a post in the last day, week, month
or year; pinned topics stay on top. The choice is in the address, so the
pages keep it. No migration. See
[Moderation](moderation.md#sorting-a-forums-topics).

Why a post was edited: the edit form takes an optional reason, one line
of up to 255 characters, shown after "edited" on the post and with each
version in its edit history. A moderator editing someone else's post
gives it the same way, and the log keeps it. The importers bring
phpBB's and SMF 2.1's edit reasons. Migration 0062. See
[Edit history](moderation.md#edit-history).

Attachments where the post puts them: `![text](attachment:N)` shows a
post's Nth attachment in its text, at its size, instead of under the
post; **Insert** buttons by each attachment and each file chosen write it
at the cursor, and removing an attachment renumbers the text. Importing
from phpBB (`[attachment=N]`) and SMF 2.1 (`[attach id=N]`) puts images
back where they were in the text. No migration. See
[Moderation](moderation.md#images-and-files).

Files that are not images: a post can carry PDFs, text, archives and
office documents along with its images, up to four in all, each up to
`RUSTBB_UPLOAD_MAX_MB`. They are kept as they came, listed under the post
with their names and sizes, and only ever downloaded; web pages, SVG,
scripts and programs are refused, and so is a file that does not begin as
its type does ([the types](moderation.md#images-and-files)). New
members' limits count them as images. The phpBB and SMF importers bring
them too, where they used to leave them out, and SMF's topics that waited
for approval now come over waiting, as its replies do. Migration 0031
adds the file's name to the uploads.

Images from other sites: an image in a post or a private message whose
address is on another site (`![text](https://…)`, and the `[img]` the
importers bring, which now come over as images) is shown again, fetched
by the forum rather than the reader's browser and served from the
forum's own address, so the other site learns neither the reader nor
the page. Only over HTTP or HTTPS on ports 80 and 443, to addresses on
the public internet, checked again after each redirect; up to the upload
limit; decoded and encoded again as uploads are, so never SVG. Kept in
`remote/` in the uploads directory up to `RUSTBB_REMOTE_IMAGES_MB` (500
by default), the least recently shown going first; one that cannot be
fetched stays a link and is not tried again for a day. Administrators
turn it off under **Admin → Settings**. Migration 0056. See
[Moderation](moderation.md#images-from-other-sites).

Spoilers: text between `>!` and `!<` stays hidden until a reader clicks,
taps or reaches it with the keyboard, and a quote whose first line starts
`>!` hides behind **Spoiler**, which opens it, with no JavaScript. Quoting
keeps them hidden; search results, feeds, link previews and excerpts say
"[Spoiler]" instead. The phpBB importer brings a forum's own `[spoiler]`
BBCode as spoilers, the SMF one the usual mods' `[spoiler]`, both with
their titles. No migration. See [Moderation](moderation.md#spoilers).

Signatures: members write one under **Settings → Profile**, up to 300
characters and three lines of Markdown without images or headings,
shown under each of their posts in topics. **Show signatures under
posts** there hides everyone's. A forum's moderators can clear a
member's signature, which the log records; a member timed out from
posting cannot change theirs. The phpBB and SMF importers bring
signatures as signatures, cut to fit, instead of into "About me". In
the data export; deleting an account clears it. Migration 0039 adds
the signature
([Moderation](moderation.md#signatures)).

Drafts: what a member types into a reply, a new topic or a new private
message is kept on the server, one draft for each place, saved a few
seconds after they stop typing (or with **Save draft** without a
script), and fills the form in again when they come back. `/drafts`
lists them to go on writing or delete. Posting clears a draft, one left
alone for 90 days goes, and attached files are not kept. The phpBB and
SMF 2.1 importers bring members' drafts of replies and topics. Migration
0035 adds them ([Moderation](moderation.md#drafts)).

Bookmarks: **Bookmark** above any post keeps it on the member's own list
at `/bookmarks`, linked in the header, newest first, with a note if they
want one. Nobody else sees it. A bookmark of a post they can no longer
read is hidden until they can again, and deleted posts drop off. The data
export lists bookmarks, and deleting an account deletes them. Migration
0034 adds them ([Moderation](moderation.md#bookmarks)).

Blocking hides posts: a member who blocks someone, as for private
messages, now sees each of their posts folded to one line they can open,
their topics marked in forum lists, and no notifications of their posts.
Moderators see everything as it is in the forums they moderate
([Moderation](moderation.md#private-messages)).

New posts and unanswered topics: **New posts** in the header lists
every topic with posts the member has not read, across the forums they
may read, newest first, each linking to its first unread post, with
**Mark all read**. **Unanswered**, on the front page, lists open topics
nobody has replied to yet, for visitors too. Both leave out topics by
members one blocks. No migration
([Moderation](moderation.md#new-posts-and-unanswered-topics)).

Advanced search: search can be narrowed to posts by a member, to titles
only, and to the last day, week, month or year, and ordered newest
first; a member's name alone lists all their posts, and each profile
links to them (**All posts**). phpBB's and SMF's links to a member's
posts lead there. See [Moderation](moderation.md#search).

Subforums: under **Admin → Categories & forums**, a forum can sit
inside another forum of its category, to any depth; moving a forum to
another category takes its subforums along, and deleting one asks where
they go. A forum's page lists its subforums above its topics; the front
page names them under their parent, whose topics, posts, last post and
"New posts" mark include them. Breadcrumbs show the way down. Each
keeps its own access and moderators, and readers see only those they
may read. The phpBB and SMF importers keep forums inside forums instead
of joining their names. Migration 0040 adds the parent
([Moderation](moderation.md#subforums)).

Forums that are links: under **Admin → Categories & forums**, a forum
with no topics and no subforums can be given an address (`https://…`,
`http://…`, or a path on the forum) and becomes a link in the forum
list, marked **Link**, with how many times it was followed; it holds no
topics, moderators or watches and stays out of search and the sitemap.
Importing brings phpBB's links and SMF's redirect boards as such, with
their counts. Migration 0059. See
[Moderation](moderation.md#forums-that-are-links).

How often a topic is read: a forum's topic list has a Views column, and
a topic's page says how many times it was read; once an hour for each
member and each visitor's network, not for the topic's author or
crawlers, counted in memory and written every minute, with nothing
recording who read what. Importing brings phpBB's and SMF's views.
Migration 0060. See [Moderation](moderation.md#how-often-a-topic-is-read).

The forum as an app: every forum has a web app manifest, so browsers
offer to install it and phones add it to their Home Screen, where it
opens in a window of its own with the forum's name, header colour and
icon. Administrators upload the icon under **Admin → Settings**; until
then it is a speech bubble in the header colour. On an iPhone or iPad, a
forum opened from the Home Screen takes browser push, and **Notify this
browser** says to add it there first. Pages also have the icon for their
browser tab. Migration 0052. See
[Configuration](configuration.md#the-forum-as-an-app).

### Notifications and private messages

Notifications on the forum: a bell in the header shows how many are new,
kept current by live updates, and opens a list of replies to one's
topics, mentions, replies in watched topics, new topics in watched forums,
private messages, and for moderators reports and posts that wait, newest
first. News of one topic is one line while unread ("3 new replies");
opening one marks it read, and **Mark all read** clears the count. It
needs no Telegram account or email address, so the **Watch** buttons and
**Settings → Notifications** are there without a bot or mail server.
Kept 90 days, at most 500 a member; in the data export. Migration 0050.
See [Moderation](moderation.md#notifications).

Browser push: under **Settings → Notifications**, **Notify this browser**
has the forum send notifications to that browser or phone, as it sends
them by Telegram, with no app and no third-party account, on any forum,
with or without a bot or mail server. Each is encrypted for the browser
(RFC 8291) and signed with the forum's own key (VAPID, RFC 8292), made
on first use and kept in the database, so the push service sees only
that something was sent. Only Google's, Mozilla's, Apple's and
Microsoft's push services' HTTPS addresses are taken. Up to ten browsers
a member, listed with **Remove**; one its push service says is gone is
removed. The service worker is `/sw.js`. No new dependency. Migration
0051. See [Moderation](moderation.md#notifications-in-the-browser).

Notifications by email:

- With a mail server in `RUSTBB_SMTP_HOST` and `RUSTBB_SMTP_FROM` (and
  `RUSTBB_SMTP_PORT`, `RUSTBB_SMTP_SECURITY`, `RUSTBB_SMTP_USER`,
  `RUSTBB_SMTP_PASSWORD`), members can get their notifications by email:
  under **Settings → Notifications** they add an address, confirmed by a
  link sent to it, and choose Telegram, email or both. Members without
  Telegram, who got none until now, get email. Off without a mail server.
  See [Email](email.md).
- Email is for notifications only, never for signing in. Each one has a
  one-click unsubscribe link (RFC 8058) that stops all email and removes
  the address. The address is in the member's data export and goes with
  the account.
- RustBB's own small SMTP client sends them, over STARTTLS or TLS with the
  certificate checked, through the TLS library and roots already in the
  binary: no new dependencies. `rustbb check` connects, starts TLS and
  signs in (migration 0026 adds the address, the choice and each queued
  notification's way).

A daily digest: members who get email choose under **Settings →
Notifications** one email a day, at an hour they pick (in UTC), instead
of one for each reply, mention, new topic in a watched forum and private
message. It lists each with its link, leaves out what no longer needs
telling, and is not sent on a day with nothing new. Telegram messages,
and moderators' messages about reports and waiting posts, still come at
once. Migration 0048. See [Email](email.md#a-daily-digest).

Watching forums: **Watch** at the top of a forum sends a message, by the
bot or email, about every new topic in it, as a watched topic does about
replies, under the same switch. **Settings → Watched** lists forums and
topics, each with **Stop watching**. Only forums the member may read,
checked again when the message goes; a topic by someone they block sends
nothing. The phpBB and SMF importers bring members' watched forums and
topics (phpBB's `forums_watch` and `topics_watch`, SMF's `log_notify`).
The Watch buttons now also show on a forum with a mail server and no
bot. Migration 0038 adds the watches
([Telegram](telegram.md#notifications)).

Messages to every member: under **Admin → Message members**, an
administrator sends one message to every member, or to a group's. Each
sees it under the bell and gets it by Telegram, email or browser push
as they get notifications, never in a digest, unless they turned such
messages off under **Settings → Notifications**; banned members get
nothing. The log notes who sent what to whom. Importing keeps who
declined phpBB's mass email or SMF's newsletters. Migration 0061. See
[Moderation](moderation.md#messages-to-every-member).

Conversations of several: **New message** to several usernames,
separated by commas, starts a private conversation of up to ten members
with a title. Any member writes in it, adds others (who read from when
they join) and can leave. The importers bring a phpBB or SMF message
sent to several members as one such conversation instead of one for
each pair. Migration 0044. See
[Moderation](moderation.md#private-messages).

### Moderation

How long a post can be edited: under **Admin → Settings**, an
administrator sets how many minutes after posting members may still
edit their posts (no limit by default, as before); after that the post
has no **Edit** for its author. A moderator can also lock one post
against its author's edits, and unlock it; the author sees "editing
locked", and the log records both. Moderators can always edit. The
importers bring phpBB's `edit_time` and its locked posts, and SMF's
`edit_disable_time`. Migration 0063. See
[Moderation](moderation.md#how-long-a-post-can-be-edited).

First posts that wait for a moderator: **Admin → Settings** can hold up to
five of a new member's first posts (0, the default, holds none). Only the
author, who sees them marked as waiting, and the forum's moderators see
them, under **Waiting for a moderator** on the Reports page, counted in
the header. **Approve** puts the post in the forum as if just written,
with its notifications, and trusts the member; **Delete** drops it.
Nothing else counts, searches, lists or announces a waiting post. The
phpBB importer brings topics and replies that waited for approval over
as waiting, and the SMF importer such replies, instead of leaving them
out. Moderators hear of each waiting post as of a report, by the bot or
by email, with a link to the queue (the same switch under **Settings →
Notifications** turns both off). See
[Moderation](moderation.md#first-posts-that-wait-for-a-moderator).

New members are limited until trusted: until they have been here a day
and written two posts (**Admin → Settings**; 0 and 0 for no limits),
their posts and bio cannot hold links or images, and they can start
private conversations only with staff. Each refusal says when it ends.
Moderators everywhere can trust a member at once, or take trust away, on
their profile. Members from before the upgrade, and imported members who
had posted, start trusted. See [Moderation](moderation.md#new-members).

Removing a spammer in one step: **Remove as spammer** on a member's
profile, for moderators everywhere and administrators, bans them for good
and erases every topic, post, poll, reaction and private message of
theirs, with their bio and avatar; notifications about their posts that
have not gone out are dropped, and reports of them closed. Optionally the
addresses they signed in from are banned for 30 days. A page says what
goes first; the log gets one entry. Not for moderators or administrators.
`rustbb user purge` does the same on the server. See
[Moderation](moderation.md#removing-a-spammer).

Warnings: a forum's moderators can **Warn** a member about a post, with
a reason the member is shown by the bot or email and under **Settings →
Warnings**, with a notice on every page until they read it, and without
who gave it. Moderators see a member's warnings on the profile and can
withdraw one; the log records both. Moderators and administrators cannot
be warned. Migration 0036 adds them ([Moderation](moderation.md#warnings)).

Time out from posting: moderators everywhere and administrators can stop
a member posting for 1 to 30 days with a reason, from the profile or with
`rustbb user timeout <username> <days>`. The member still signs in and
reads; every page tells them until when and why. It ends by itself or
with **End time out**, and **Admin → Bans** lists time outs with the bans.
Migration 0037 adds it to the account
([Moderation](moderation.md#time-out-from-posting)).

Notes on members: on a member's profile, the forum's moderators and
administrators write notes about them for each other, up to 1,000
characters in Markdown, listed with who wrote each, newest first together
with the member's warnings. The member never sees them on the forum; their
data export has them without who wrote them. A note is deleted by its
writer or an administrator, and the log records both. Importing from
phpBB brings its moderators' notes on members. Migration 0053. See
[Moderation](moderation.md#notes-on-members).

Many topics at once: on a forum's page its moderators tick topics and
**Lock**, **Unlock**, **Pin**, **Unpin**, **Move** or **Delete** them
together, after one page that names them and asks; each is logged as if
done alone, and deleted ones can be restored as before. Works without
JavaScript. See [Moderation](moderation.md#many-topics-at-once).

Announcements everywhere: moderators of every forum can **Pin everywhere**
a topic, which then heads the front page and every forum's list, for
whoever may read its forum; **Unpin** ends it, and the log records both.
The phpBB importer brings global announcements this way instead of
pinning them in their own forum. Migration 0043. See
[Moderation](moderation.md#announcements).

Restoring deleted topics: a topic a moderator deletes is hidden for 30
days instead, with its posts, and its forum's moderators find it under
**Reports → Deleted topics**, where **Restore** puts it back with its
posts, poll and bookmarks; both are logged. After 30 days it goes for
good. A member deleting their own topic with no replies, removing a
spammer and deleting an account with "erase my posts" still delete at
once. Migration 0042 adds when and by whom a topic was deleted
([Moderation](moderation.md#deleted-topics)).

Ranks: **Admin → Ranks** makes titles that come with a number of posts
("Newcomer" from 0, "Regular" from 100) and special ranks, each with an
optional small image. Administrators give special ranks under **Admin →
Users**, which the log records. A member's rank shows under their name
beside each post and on their profile. The phpBB importer brings
`ranks` and members' special ranks, the SMF one post-count groups as
ranks. Migration 0041 adds the ranks and copies the uploads table to
allow their images ([Moderation](moderation.md#ranks)).

Censored words: **Admin → Settings** takes a list of words, each shown
as asterisks or as a replacement, matched whole and without regard to
case, with `*` for any letters. They are replaced wherever text is
shown: posts, titles, polls, private messages, profiles, search results,
feeds, link previews and notifications. What was written is kept, so
editing shows it and a new list changes every page. The phpBB and SMF
importers bring the forum's list. No migration
([Moderation](moderation.md#censored-words)).

Viewing the forum as a member: once the server allows it with `rustbb
settings set impersonation on`, Admin → Users has **View as**, which shows
the forum as that member sees it, with a banner and **Stop viewing** on
every page, for half an hour at most. Nothing changes while viewing: forms
are refused, and topics stay unread. The member's private messages are
listed without their text and do not open, and their email address is
hidden. Never as an administrator or a banned member. Starting and
stopping go to the moderation log. Off by default, and an administrator
cannot switch it on from the browser. See [Moderation](moderation.md#viewing-the-forum-as-a-member).

### Running a forum

Backups by the forum itself:

- With `RUSTBB_BACKUP_PATH` set, a running forum backs itself up there
  every day: a consistent copy of the database and the new uploads. It
  keeps the last seven days and four weeks, and removes older copies and
  the uploads none of the kept copies has. A failed backup is logged,
  shown on the Admin page, and tried again an hour later.
- `rustbb restore` puts a backup back on a stopped forum: the newest by
  default, checked first, with the database it replaces kept beside it.
  A serving forum now holds a lock, `rustbb.db.lock` beside the database,
  so restoring, or starting a second server on the same database, is
  refused while it runs.
- Admin and `rustbb check` show the newest backup, and warn when there
  are none, the newest is more than two days old, or they sit on the
  database's own disk; `rustbb_backup_time_seconds` is for alerts. See
  [Deployment](deployment.md#backups).
- Off-site copies: with `RUSTBB_BACKUP_S3_*` and
  `RUSTBB_BACKUP_RECIPIENT` set, each copy and upload also goes to
  S3-compatible object storage (AWS, Backblaze B2, Cloudflare R2,
  Hetzner, SeaweedFS), encrypted on the server to an age public key. The
  server holds only the public key, so neither the storage nor anyone
  who takes the server can read them. The bucket keeps copies by the same
  rule. `rustbb backup-key` makes the key pair; `rustbb restore --bucket
  --identity FILE` brings a forum back on a new server, and any copy also
  opens with the age tool. `rustbb check` asks the bucket whether the key
  works; `rustbb_backup_offsite_time_seconds` is for alerts. See
  [Deployment](deployment.md#off-site-copies).
- New in the binary for that: x25519-dalek and curve25519-dalek
  (BSD-3-Clause), for the keys; see `rustbb licenses`.

Sign-in that cannot strand a forum:

- `rustbb check` warns when Telegram is set up but the forum is not on
  `https://` port 443, where alone Telegram's login widget appears; and,
  online, asks the widget, as a browser would, whether it may appear on
  the forum's address, explaining "Bot domain invalid" (fix `/setdomain`
  with the bare domain) and "oauth.telegram.org refused to connect" (the
  port).
- `rustbb check` fails, and the server logs at every start, when no way to
  sign in can work and the forum has no administrator yet, or when
  registration is closed and nobody can open it. Until now it said all
  was well, and `RUSTBB_ADMIN_TELEGRAM_ID` hid the missing administrator
  even where Telegram could not work.
- The docs explain port 443, the bare domain for `/setdomain`, both
  symptoms, and what to do when nobody can sign in ([Sign-in](sign-in.md#nobody-can-sign-in)).
- `rustbb settings get` prints the site settings, and `rustbb settings set`
  changes the registration mode, name, language or sign-up with a passkey
  from the server, for a forum nobody can sign in to yet or a setup by
  script. A running forum rereads its settings every minute, so it needs
  no restart.

### Importing from phpBB and SMF

Banned addresses from phpBB and SMF: `rustbb import phpbb` and `rustbb
import smf` bring the address bans in force, with their reason and end,
as banned addresses under **Admin → Bans**. phpBB's `203.0.113.*` and
SMF's ranges become the fewest ranges (CIDR) that cover exactly what
they covered; a ban that no few ranges cover exactly, one wider than
/16, one holding an address phpBB excluded from bans, and bans of email
addresses and host names stay behind, and the import counts them. No
migration. See [Moving from phpBB or SMF](importing.md).

Warnings and bookmarks from phpBB and SMF: `rustbb import phpbb` brings
the warnings phpBB's moderators gave, with the reason from its log, who
gave each and the post it was about, and members' bookmarked topics, as
bookmarks of each topic's first post; `rustbb import smf` brings 2.0's
and 2.1's warnings. They come already seen, so members get no notice of
old warnings. The import counts both. No migration. See
[Moving from phpBB or SMF](importing.md).

`rustbb import smf` reads SMF 1.1 too, whose tables spell their columns
`ID_MEMBER` and `posterTime`: members, boards with 1.1's permission modes,
topics, posts, polls and private messages; not its attached files yet. With
`--messages`, private messages from or to members whose accounts were
deleted now come over as well, in conversations with the `guest` account,
instead of being left out. See [Moving from SMF](importing.md#moving-from-smf).

SMF 1.1's attached files: `rustbb import smf --files` brings them with
their posts, and members' avatars kept among them, finding each under the
name SMF 1.1 gave it (the attachment's number, the name made plain and its
MD5, or the plain name alone), as it does 2.0's and 2.1's. No migration.
See [Moving from phpBB or SMF](importing.md).

phpBB 3.0 and 3.1 formatting: posts, signatures and private messages an
upgraded board still keeps as phpBB 3.0 or 3.1 stored them come over with
their formatting, as 3.2's do, instead of as plain text: bold, italics,
links, quotes with their author, code and lists. No migration. See
[Moving from phpBB or SMF](importing.md).

phpBB's smilies as emoji: the smilies phpBB comes with (`:)`, `:D`,
`;)`, `:lol:`, `:roll:` and the others) come over as emoji, the same as
SMF's, in posts, signatures and private messages, from phpBB 3.2's
format and from 3.0's and 3.1's alike, instead of as their codes. A
forum's own smilies keep their code. No migration. See
[Moving from phpBB or SMF](importing.md).

SMF's likes: `rustbb import smf` brings SMF 2.1's likes of posts as 👍
reactions by the members who gave them, instead of leaving them out
([Importing](importing.md#moving-from-smf)).

Accounts for names: `rustbb import phpbb` and `rustbb import smf` take
`--name-accounts`, which gives the posts of guests and of members whose
accounts were deleted there an account for each name they were written
under, instead of one `guest` account for all; private messages from a
deleted member come from theirs too. Such an account can be handed over
with a claim code like a member's ([Importing](importing.md)).

## 0.9.2

The first published 0.9 release. 0.9.0 and 0.9.1 were tagged but never
published: 0.9.0's release was held back for the advisories below, and
0.9.1's release build ran out of disk. 0.9.2 is 0.9.1's code with the
release build fixed, so read the 0.9.0 section too when upgrading from 0.8.

Migrates the database when upgrading from 0.8: migrations 0023 and 0024,
from 0.9.0. Nothing changes the database after 0.9.0.

On top of 0.9.0, three dependencies with advisories published since it
are updated:

- **ammonia** 4.2.4 to 4.2.5 (RUSTSEC-2026-0533). Embedded SVG and MathML
  could get past HTML sanitizing as a mutation XSS. RustBB renders the
  text members write through ammonia, so a member could have placed script
  in a post. Upgrade.
- **url** 2.5.8 to 2.5.9 (RUSTSEC-2026-0592): a stack overflow in
  `Url::origin()` on nested `blob:` URLs.
- **cookie** 0.18.2 to 0.18.3 (RUSTSEC-2026-0594): private cookie nonces
  could repeat in a process that forks. RustBB doesn't fork.
- Two advisories are acknowledged rather than fixed, with the reasons in
  `deny.toml`: the SQLite `-wal` page-size bug (RUSTSEC-2026-0459; no sqlx
  release allows the fixed SQLite yet, and RustBB opens only its own
  database), and chrono being unmaintained (RUSTSEC-2026-0543; not a
  vulnerability).

## 0.9.1

Tagged, never published: its release build ran out of disk. Its changes
are in 0.9.2. Does not migrate the database.

## 0.9.0

Splitting and merging topics, an opt-in check for new releases, and
fixes to deleted posts, large uploads and feeds.

Migrates the database: migrations 0023 and 0024.

Splitting and merging topics:

- Moderators split posts off a topic, into a new topic or another one,
  ticking them on its **Split** page, and **Merge** a topic into another,
  named by its number or address. Forum moderators can within the forums
  they moderate. The log records both.
- Posts keep their numbers and addresses and are shown in the order they
  were written. The first post of a topic stays with it. A merge brings
  the topic's poll along, unless both topics have one.
- Read marks follow the posts without hiding anything unseen, watchers
  carry over, and nobody gets a bot message about it.
- A merged topic's addresses redirect permanently to the topic it went
  into (migration 0024). See [Splitting and merging
  topics](moderation.md#splitting-and-merging-topics).

Update check:

- With `RUSTBB_UPDATE_CHECK=1`, RustBB asks GitHub once a day whether a
  newer release is out, and the Admin page says so, with a link to its
  notes. It is off unless set. Each check is one HEAD request to
  `https://github.com/rustbb/releases/releases/latest`, saying only
  `User-Agent: RustBB`; nothing about the forum is sent. See [Learning of
  new releases](upgrading.md#learning-of-new-releases).
- `rustbb check` says whether it is on, and tries it once when it is.

Fixes:

- Deleting a post no longer names the moderator who deleted it as the
  author of its last text in the edit history. The forum's moderators see
  who deleted a post, and when, on the topic and in its history; its
  author's data export says whether they or a moderator deleted it.
  Migration 0023 finds who deleted the posts deleted before it from the
  moderation log (a moderator's deletion is logged, an author's own is
  not) and puts back their last editor. `rustbb import phpbb` brings over
  who deleted a post.
- An image larger than `RUSTBB_UPLOAD_MAX_MB` is refused as it arrives:
  only that much of it is kept in memory, not the whole file.
- Feeds make links to the forum absolute in the HTML itself, so a post
  that shows `href="/x"` as code no longer gets the forum's address in
  it.

## 0.8.0

Pages that keep themselves up to date, and an importer for SMF forums,
windows-1251 boards included.

No database migration.

Live updates:

- Open pages keep themselves up to date, in browsers with JavaScript. On
  a topic's last page, replies posted since it opened show as a button
  under the posts, "2 new replies: show them", which adds them to the
  page; nothing moves before it is pressed, and screen readers announce
  the count. The header's counts of unread messages and open reports
  change as they do. Without JavaScript pages work as before.
- Each open page holds one connection to `/live`. At most
  `RUSTBB_LIVE_MAX_CONNECTIONS` (1,000 unless set; `0` turns live updates
  off) are open at once, and 20 per visitor; past either, pages simply do
  not update. `rustbb_live_connections` in the metrics counts them.
- Web servers in front need nothing new: the stream asks Nginx not to
  buffer it and Xenia not to compress it. See [Live
  updates](deployment.md#live-updates).

Importing SMF:

- `rustbb import smf` brings an SMF 2.0 or 2.1 forum into a new one, as
  `rustbb import phpbb` does for phpBB: members (who claim their accounts
  with codes), boards and their permissions, moderators, topics and posts
  in Markdown, edits, polls, attached images and avatars, ignore lists as
  blocks, and with `--messages` private messages. Unapproved posts and the
  recycle bin stay behind.
- Boards in windows-1251, as Russian SMF boards before 2.1 were, come over
  whether the dump kept the bytes (`--default-character-set=latin1`) or
  turned them into UTF-8; `--charset` names another character set. A dry
  run shows a few names and titles, and warns about text that still looks
  garbled.
- SMF's old links redirect: `/index.php?topic=12.0`, `?msg=34`,
  `?board=3.0`, profiles, attachments, and `/index.php/topic,12.0.html`.
  [Moving from SMF](importing.md#moving-from-smf) has the details.

## 0.7.1

Fixes security issues found by an internal review of 0.7.0: upgrade.
[Security](security.md#reviews) lists them. The phpBB importer also
brings polls, foes and, if asked, private messages over. No database
migration.

Security:

- A Telegram login works once, whatever it leads to, and only in the
  browser the forum just showed the widget to. Before, a copy of the
  login address could register the Telegram account as someone else's,
  or sign in as its owner once they had registered.
- An uploaded image's memory is checked before it is decoded. Before, a
  few bytes could take about a gigabyte.
- An account at a provider is added at once only from its button under
  **Settings → Sign-in**, now a form; a link from elsewhere asks first.
- Rate limits, and banning a member's last address, count an IPv6
  visitor by their /64.
- The moderation log and a member's data no longer name staff-only
  forums their reader may not read, and messages about reports go only to
  those who still moderate.
- A poll's author can no longer change, close or delete it in a locked
  topic, nor delete their topic along with others' votes in its poll.
- Passkey use counts, Telegram fields with line breaks and repeated
  `X-Forwarded-For` lines are handled more strictly.
- Passkeys: the docs no longer promise that signing in always takes the
  device's PIN or fingerprint; a security key without a PIN takes a touch.

Importing phpBB:

- `rustbb import phpbb` brings polls over, with their members' votes
  (votes by guests and by accounts left out stay behind), and phpBB's
  foes as blocks. Members who turned private messages off in phpBB keep
  them off.
- With `--messages`, private messages come over too, into a conversation
  for each pair of members, all of them read. Without it they stay
  behind, as before.

## 0.7.0

FreeBSD packages and a pkg repository, reactions on posts, polls in
topics, and private messages between members.

Database: migrates, with migrations 0020 (a `reactions` table: who left
which reaction on which post), 0021 (`polls`, `poll_options` and
`poll_votes`) and 0022 (`conversations`, `conversation_members`,
`messages`, `blocks` and `message_reports`; two member settings; and
`notifications` copied into a table whose rows may be about a private
message instead of a post).

Reactions:

- Members react to posts with 👍 ❤️ 😂 😮 😢 👎, each once, and take a
  reaction back by pressing it again. Anyone who may read the forum may,
  also in locked topics and where they may not reply, but not to their
  own posts. Without JavaScript the buttons are a form; with it the page
  stays where it is.
- Visitors see the counts. Members also see who reacted, in each button's
  description and on the post's **Who reacted** page, where the forum's
  moderators can remove a reaction; the moderation log records it.
- A member's data export lists their reactions. Deleting an account
  removes them, and `--erase-posts` also removes the reactions to the
  posts it erases. Reactions send no bot notifications.

Polls:

- Whoever starts a topic can add a poll: 2 to 10 options, one choice or
  up to a number, open for a number of days or until closed. Moderators
  can add one to a topic later. The forum's list marks topics with a
  poll.
- Members who may reply vote, and can change or withdraw their vote until
  the poll closes; locked topics take no votes. Votes are anonymous, and
  the counts show after voting, to those who cannot vote, and to
  everyone once the poll closes.
- Until the first vote its author and moderators can change or delete
  it; afterwards they can close it, and moderators delete it. The
  moderation log records moderators' changes to other members' polls.
- The data export lists the member's polls and votes. Deleting an account
  keeps its votes, for the deleted account; `--erase-posts` also removes
  its polls.

Private messages:

- Members write to each other in private conversations, one for each
  pair: from a profile's **Send a message**, or **Messages** in the
  header, which counts conversations with unread messages. Markdown as
  in posts, no images.
- Starting a conversation takes a first post and is limited to five an
  hour (moderators, forum moderators and administrators aside). Messages cannot be edited
  or deleted; each member can remove a conversation from their list,
  and it is deleted once both have.
- Members block others, or turn private messages off under Settings; a
  blocked member is told only that the other does not take their
  messages.
- The bot tells members about new messages, saying who wrote but not
  what; Settings, Notifications turns it off.
- Nobody else reads conversations. A member can report a message; the
  report queue of moderators everywhere and administrators shows it with
  up to five messages before it, and the bot tells them.
- The data export lists the messages a member sent and whom they
  blocked. Deleting an account keeps its messages for the other member;
  `--erase-posts` also erases their text.

Installing:

- FreeBSD 14 and 15, amd64 and arm64: each release has a FreeBSD archive
  and the package `rustbb`, which adds the user `rustbb` and the rc.d
  service, with its settings in `/usr/local/etc/rustbb/env` and the
  database in `/var/db/rustbb`. It does not start the forum on a new
  install, and on an upgrade a running forum goes on until
  `service rustbb restart`. Deployment, FreeBSD in
  the docs explains it. The install script points FreeBSD to the package.
- A pkg repository for FreeBSD, `https://rustbb.github.io/pkg`, signed by
  RustBB's RSA key `rustbb.pub` (SHA-256 `ff1acecac4db6aa020212bb93e3b540f`
  `e52b4a12bd6cb5ead18854375004b567`), so `pkg upgrade` brings new releases. Deployment,
  FreeBSD says how to add it.

Security:

- pulldown-cmark, which renders posts, is updated to 0.13.6 for
  RUSTSEC-2026-0433 (slow parsing of nested image wikilinks). RustBB does
  not turn wikilinks on, so forums were not exposed to it.

## 0.6.0

Moving from phpBB, packages for Debian, Ubuntu, Fedora and Enterprise
Linux with their own repositories, a Homebrew tap, an install script, and
a security policy.

Database: migrates, with migration 0019 (claim codes for accounts
imported from phpBB, and which phpBB numbers they and their images had).
The database is backed up first.

Moving from phpBB:

- `rustbb import phpbb DUMP` imports a phpBB 3.2 or 3.3 forum from a
  MySQL or MariaDB dump into a new forum: members with their roles,
  signatures and bans, categories and forums with who may read and post,
  forum moderators, topics and posts (BBCode becomes Markdown), and with
  `--files` attached images and avatars. Forums, topics and posts keep
  their numbers, and phpBB's links (`viewtopic.php`, `viewforum.php`,
  `memberlist.php`, `download/file.php`) redirect to them. Names that are
  not Latin letters are transliterated. `--dry-run` checks everything and
  changes nothing. Passwords, email and IP addresses are not read.
- Imported members claim their accounts with a code from Admin, Users or
  `rustbb user claim`, entered on the registration page after signing in
  with Telegram or another provider, even while registration is closed.
- Moving from phpBB in the docs explains it.

Security:

- Vulnerabilities are reported privately through GitHub's private
  vulnerability reporting on rustbb/releases, whose new security policy
  (`SECURITY.md`) says what happens next. Security in the docs says so,
  and will list the external review's findings and fixes.

Installing:

- Debian and Ubuntu packages (`rustbb_VERSION_amd64.deb`, `_arm64`) and
  rpms for Fedora and EL9/EL10 (`x86_64`, `aarch64`) come with each
  release. They install the binary as `/usr/bin/rustbb`, the systemd
  unit and `/etc/rustbb/env`, and do not start the forum until it is set
  up; an upgrade keeps the settings and restarts a running forum. The
  Debian package suggests `xenia-server`.
- `https://rustbb.github.io/install.sh` installs a release on Linux as a
  systemd service, or the binary alone on macOS or without root, after
  checking the archive against `SHA256SUMS` (and its signature, when
  cosign is installed). Run again, it upgrades.
- APT and dnf repositories, `https://rustbb.github.io/apt` and
  `https://rustbb.github.io/rpm`, signed by RustBB's key
  `8A5C 916C 2231 973F 4D69 F84D 675A 145E BCF4 5CC2`, so `apt upgrade`
  and `dnf upgrade` bring new releases. Deployment, Packages says how to
  add them.
- Homebrew, for trying RustBB out on macOS or Linux:
  `brew install rustbb/tap/rustbb`, then `brew services start rustbb`.
- Deployment in the docs has a Packages section.

## 0.5.0

Community essentials: more ways to sign in, bot notifications, search,
unread tracking, mentions and watched topics, moderation tools, per-forum
permissions, avatars and images, feeds, English and Russian, and the
forum's own look.

Database: migrates, with migrations 0009 to 0018 (sign-in methods move
from the `users` table's Telegram columns to new `identities` and
`passkeys` tables, and `users` is rebuilt; a `notifications` table,
notification settings for members and the topics they watch; search
indexes for topic titles and posts; reading marks per member, forum and
topic, and each topic's last post; forum moderators, reports, post edit
history and the moderation log; who may read and post in each forum;
uploaded images and avatars; each member's language; the forum's logo
among the uploads). The database is backed up first.
After upgrading, everything already on the forum counts as read. If you
pinned `api.telegram.org` to IPv4 in `/etc/hosts` because 0.4.0 could
not reach Telegram, remove that line (see Running a forum below).

Signing in:

- Besides Telegram, members can sign in with OpenID Connect providers
  such as Google, Keycloak or Authentik (`RUSTBB_OIDC_<NAME>_ISSUER`,
  `_CLIENT_ID`, `_CLIENT_SECRET` and an optional `_LABEL`), with GitHub
  (`RUSTBB_GITHUB_CLIENT_ID` and `_CLIENT_SECRET`), and with passkeys. A
  forum without Telegram is possible. Sign-in in the docs explains the
  setup for each provider.
- One account can have several ways to sign in: Settings, Sign-in lists
  them, adds Telegram, the providers you set up and passkeys, and removes
  any but the last. Passkeys need the forum on https:// (or localhost) and
  are added after signing in another way.
- `rustbb check` shows the redirect address to register with each
  provider, and asks each OpenID Connect provider whether it answers.
- Invitation codes work for every way of signing in; invitations for a
  Telegram username and invitation requests stay with Telegram accounts.
  Open registration now reads "anyone who can sign in".
- `rustbb user list` and Admin, Users show how each member signs in,
  instead of a Telegram id. A member's data download lists the accounts
  and passkeys they sign in with, under `sign_in_accounts` and `passkeys`
  instead of `telegram`.

Notifications:

- Members who sign in with Telegram get a bot message when someone
  replies to their topics, with the title and a link. Replies that come
  before the message is sent join it. Members turn them off under
  Settings, Notifications.
- Mentions: `@username` in a post links to that member's profile, and
  the bot tells them (at most ten people per post; not in code or
  links).
- Watched topics: the Watch button at the top of a topic, and Settings,
  Watched topics to list and stop them; the bot tells watchers about new
  replies. Members can choose to watch every topic they reply to.
- Each kind (replies, mentions, watched topics) can be turned off under
  Settings, Notifications; someone who is several at once gets one
  message.
- Sending happens in the background and is tried again when Telegram
  cannot be reached; members who blocked the bot are not tried again. New
  metrics: `rustbb_notifications_total` and
  `rustbb_notifications_waiting`. The data download includes them.

Finding things:

- Search: a search box in the header, and a Search page that can keep to
  one forum. It finds topic titles and posts in which every word appears,
  as a word or the start of one ("migrat" finds "migration"), and "words
  in quotes" together; accents do not matter ("cafe" finds "café"), and
  any script works. Matching titles come first, then posts, with the
  words marked. A search for a very common word ranks the newest 1,000
  matches. Built on SQLite's FTS5: on the reference forum of 50,000 posts
  the index is a quarter of the database, and the upgrade builds it in
  under a second.
- Unread tracking: the front page says which forums have new posts, a
  forum's page marks topics with new posts, and "New" there leads to the
  first post not yet read; in a topic, posts not seen before are marked
  New. "Mark forum read" and, on the front page, "Mark all read" clear
  them. Members' own posts are never new to them, and new members start
  with everything read. The data download includes what a member has
  read.
- Feeds and search engines: Atom and RSS feeds of the newest topics in
  the forum (`/feed.atom`, `/feed.rss`) and in each forum, and of the
  newest posts in each topic, which pages link to; a sitemap
  (`/sitemap.xml`) and `robots.txt`. Pages name their canonical address
  and carry OpenGraph tags, so shared links show a title, a description
  and the first image. All of it is what visitors may read: forums for
  members or staff are left out. See Deployment, Feeds and search engines.
  The pages' meta description is now the topic's first post or the
  forum's description where there is one.

Moderation:

- Moderators for some forums only: under Admin, Categories & forums,
  each forum takes a list of moderator usernames. They moderate those
  forums (lock, pin, move between their forums, edit and delete posts,
  delete topics, reports) and are members elsewhere.
- Who may read and post, for each forum (Admin, Categories & forums):
  reading for everyone, signed-in members or staff only; posting for
  members, staff starting topics with members replying (announcements),
  or staff only (read-only). A staff-only forum is hidden from everyone
  else everywhere: the front page, its pages, search, profiles and
  notifications.
- Reports: members report someone else's post with a reason. Moderators
  of the forum see "Reports (N)" in the header and the queue, dismiss a
  report or delete the post, and get a bot message about each new report
  unless they turn that off under Settings, Notifications.
- Edit history: an edited post keeps its earlier versions, which its
  author and the forum's moderators can open.
- A moderation log of locks, pins, moves, deletions, edits of others'
  posts, dismissed reports, role and forum moderator changes, and bans.
  Moderators see it all; forum moderators see their forums'.
- See Moderation in the docs. The data download includes reports a
  member made; erasing a member's posts erases their earlier versions.

Avatars and images:

- Members choose an avatar under Settings (cut to a square, 256 pixels),
  shown with their posts and on their profile.
- Posts can carry up to four images (PNG, JPEG, GIF or WebP), added when
  writing or editing and shown under the post. Every image is decoded
  and encoded again, so the original file's EXIF (where a photo was
  taken, the camera's serial number) and anything else in it are gone;
  photos are turned upright first, and images larger than 2,560 pixels
  are scaled down. A GIF keeps its first frame.
- Images are served only to those who may read the post. They are kept
  in `RUSTBB_UPLOADS_PATH` (by default `uploads` next to the database);
  back that directory up with the database. `RUSTBB_UPLOAD_MAX_MB` (5 by
  default) limits their size; 0 turns uploads off. `rustbb check` checks
  the directory. The static Linux binary is about 1.2 MB larger (the
  `image` crate), about 12 MB in all; its notices list the new libraries.

Languages:

- RustBB speaks English and Russian. The forum's language is set under
  Admin, Settings, and is what visitors, feeds and members who chose none
  see; each member can choose their own under Settings, for the pages and
  the bot's messages to them. Plurals follow each language's rules ("21
  ответ", "3 ответа", "5 ответов"). Every string a page shows lives in
  `locales/en.toml` and `locales/ru.toml`; tests check that both have the
  same keys and placeholders, and that every key used exists. The command
  line, logs and `rustbb check` stay in English. See Configuration,
  Languages. The data download includes a member's language.

Look:

- Admin, Settings sets an accent colour (links, buttons, panel headings)
  and a header colour. An accent too light to read on the page's
  background (less than 4.5:1) is refused; the tint behind headings and
  the lighter shade for dark mode are made from it with the same
  contrast, and the header's text turns white or black to suit.
- A logo, uploaded there too, takes the site name's place in the header.
- `RUSTBB_CUSTOM_CSS` adds a stylesheet of your own after RustBB's; it is
  read at startup, and `rustbb check` shows it. See Configuration, Look.
  There are no template overrides.

Running a forum:

- The bot reaches Telegram from servers whose IPv6 route to
  `api.telegram.org` is broken. Outgoing connections (the bot, OpenID
  Connect providers and GitHub) now try a host's IPv6 and IPv4 addresses
  side by side, as browsers do, instead of spending most of the time
  limit on the first one: 0.4.0 timed out there (`rustbb check`:
  "timeout: global") and could not send bot messages. A line in
  `/etc/hosts` that pins `api.telegram.org` to IPv4 is no longer needed.
  When no address answers, the error names each one, IPv6 or IPv4, and
  what happened.
- The performance budget's load test now also searches and signs in to
  the front page.
- Stability, a new page in the docs, says what stays the same across
  1.x from 1.0 on: the settings, the commands and their options, upgrades
  from any release since 0.2.0, the public addresses (forums, topics,
  posts, profiles, feeds, the sitemap and the sign-in callbacks), the
  metrics, and the class names and colour variables a custom stylesheet
  can use. Deprecated settings and commands keep working until 2.0, and
  fixes go into the newest 1.x release. `cargo test` fails when a release
  would drop any of them.
- Command line in the docs lists every command and option.
- `env.example` now shows the OpenID Connect, GitHub and upload settings
  too.

## 0.4.0

Settings in the browser, bans with reasons and address bans, members'
sessions and data, monitoring, accessibility, and a performance budget.

Database: migrates (a new `settings` table, `deleted_at` and ban details
for users, the device, address and last use of sessions, and a new
`ip_bans` table), and adds indexes for counting posts. The database is
backed up first, as since 0.3.0. After upgrading, the site name and the
registration mode are set under Admin, Settings: the first start stores
your `RUSTBB_SITE_NAME` and `RUSTBB_REGISTRATION`, and later changes to
them are ignored (`rustbb check` says when they differ).

Running a forum:

- `rustbb check` checks the settings, the database and the Telegram bot,
  and explains each problem: an address that is not https or has a path,
  a bot token or username that cannot be right, `RUSTBB_TRUST_PROXY` that
  does not match where RustBB listens, a forum with no way to get an
  administrator, pending migrations, a database from a newer version, and
  whether Telegram accepts the token. It changes nothing, and exits with
  status 1 if anything fails. `--offline` skips asking Telegram.
- The site name, a new site description and the registration mode are set
  under Admin, Settings, and take effect at once. They are stored in the
  database. `RUSTBB_SITE_NAME` and `RUSTBB_REGISTRATION` now only give a
  forum its first values: the first start of this version stores the ones
  you have, and after that the variables are ignored (`rustbb check` warns
  while they differ). The description is shown on the front page and as
  the pages' meta description.
- Monitoring. `RUSTBB_LOG_FORMAT=json` writes logs as one JSON object per
  line, for log collectors. `RUSTBB_METRICS_BIND` (such as
  `127.0.0.1:9090`) serves Prometheus metrics on an address of its own:
  requests and their times per route, crashes, memory, the database size,
  and the number of users, topics, posts and sign-ins. `rustbb check` warns
  when that address is not a loopback one. A crash while answering a
  request is now logged with the version and the place in the source, and
  the visitor gets an error page instead of a closed connection. See the
  new Monitoring page in the docs.
- Faster front page on large forums: counting each forum's posts no longer
  reads every post (new indexes; on 50,000 posts, 23 ms to 8 ms a view).
  A performance budget now holds every change to 50 ms p95 page time and
  50 MB of memory at 100 requests a second on one CPU; Deployment in the
  docs says what a forum needs.

Bans:

- Bans have a reason and may end by themselves: Ban on Admin, Users now
  opens a form with the reason, how long (a day to a year, or for good),
  and whether to ban the address the member last used too. A banned
  member who tries to sign in is told why and until when; when the ban
  ends they can sign in again. `rustbb user ban <name> --reason ... --days
  N` does the same.
- Address bans: Admin, Bans lists banned members and addresses, and bans
  an address or a range such as `203.0.113.0/24` (up to /16, or /32 for
  IPv6), for a time or for good. Nobody from a banned address can use the
  forum. The server's own address, where a web server in front connects
  from, and the banning administrator's address cannot be banned. On the
  command line: `rustbb ip list|ban|unban`; a running server applies
  those within a minute.
- Sessions now keep the address they started from, shown to the member on
  their Sessions page, so that administrators can ban it.

Members:

- Settings, Sessions shows members where they are signed in: the browser
  and system ("Firefox on Linux"), when each session started, was last
  active and expires. They can end any other session, or all of them but
  the current one. Sessions from before this version show as "Unknown
  device". Expired sessions are now removed when the member signs in
  again.
- Members can download their data and delete their account, under
  Settings. The download is a JSON file with their account, Telegram id
  and username, sign-ins, topics and posts. Deleting signs them out and
  removes everything that identifies them; their posts stay, shown as by
  a deleted account, unless they choose to erase them too (topics only
  they wrote in are then removed). The only administrator cannot delete
  their account. Operators do the same with `rustbb user export <name>`
  and `rustbb user delete <name> [--erase-posts]`. SQLite now overwrites
  deleted data in the database file. The new Privacy page in the docs
  lists what RustBB stores, for writing a forum's privacy notice.
- Accessibility. Every page has a "Skip to content" link, one main
  heading, and labelled navigation (account, breadcrumb, pages) that says
  where you are. Whatever has keyboard focus gets a clear outline. Every
  form field has a label, and repeated buttons such as Quote, Edit,
  Delete and Save say what they act on. In the dark scheme, buttons,
  "banned" and "locked" tags and error messages now have enough contrast;
  form field borders and links within text are easier to see; small
  buttons are at least 24 pixels high. Unknown addresses now get the
  "Not found" page instead of an empty answer.

For the people who build RustBB:

- Wider tests: every route is tried by a visitor, a member, a moderator,
  an administrator and a banned member, and a real browser signs in,
  posts and signs out in CI. Nothing changes for a running forum.

## 0.3.0

Invitations without codes, automatic backups before upgrades, and
documentation at https://rustbb.github.io.

Database: migrates (invitations for a Telegram username or account, and a
new `join_requests` table). 0.3.0 backs the database up first, next to it;
see "Upgrading" in the docs for going back. Before upgrading, check your
environment file (the `env.example` item below).

Invitations:

- The administrator named in `RUSTBB_ADMIN_TELEGRAM_ID` can register
  without an invitation code, even when registration is `INVITE` or
  `CLOSED`. In 0.2.0 a new forum's first account needed a code made with
  `rustbb invite create` on the server.
- An invitation can be for a Telegram username: "For Telegram user" on
  the Invitations page, or `rustbb invite create --for alice`. When that
  account registers, the invitation applies by itself and there is no code
  to type; nobody else can use its code. Such an invitation allows one
  registration.
- People without a code can ask for an invitation from the registration
  form, with an optional note. The bot messages the administrator about
  each request, once per Telegram account. Approve or decline on Admin,
  Requests, or with `rustbb request list`, `approve <id>` and
  `decline <id>`. Approving creates an invitation for that Telegram account
  and the bot tells them to log in; there is no code to type. A declined
  account cannot ask again.
- RustBB now sends bot messages, so the server must reach
  `api.telegram.org` over HTTPS. The binary is about 1.7 MB larger (rustls
  with Mozilla's root certificates built in), and its notices now include
  the ISC and CDLA-Permissive-2.0 licenses.

Upgrades:

- Before applying migrations, RustBB backs up the database next to it, as
  `rustbb-before-VERSION-TIME.db`, and does not migrate if the copy cannot
  be written. Remove old copies when you no longer need them.
- `rustbb migrate --dry-run` lists the migrations a new version would
  apply, without changing anything.
- `rustbb backup` copies the database as it is. Before, a newer binary
  migrated the database first.
- RustBB refuses a database that a newer version migrated, with a message
  saying so.

Documentation and setup:

- The documentation is at https://rustbb.github.io: getting started,
  Telegram and invitations, configuration, deployment, Docker, the command
  line, upgrading and security. "Powered by RustBB" in the footer links
  there.
- `env.example` no longer sets `RUSTBB_BIND` and `RUSTBB_DATABASE_PATH`.
  Copied as the systemd environment file, its values overrode the unit's,
  so the service looked for its database in `/` and could not start; given
  to the image with `--env-file`, the forum listened only inside the
  container. If your environment file has these two lines from 0.2.0's
  `env.example`, remove them.

## 0.2.0

The first public release. RustBB is a classic forum (categories, forums,
topics and posts) in one executable with SQLite built in: sign-in through
Telegram with no passwords or email, user, moderator and administrator
roles, open, invitation-only or closed registration, Markdown posts,
moderation, rate limits and bans, administration pages and a command line.
Archives for Linux (static, x86_64 and arm64), macOS (arm64 and x86_64) and
Windows (x86_64), and an image for amd64 and arm64.

Database: a new forum's database is created on first start; no migration
from the 0.1.0 proof of concept.

Since the proof of concept:

- RustBB is distributed under the RustBB License (`LICENSE` in every
  archive, `/licenses` in the image): free to use for any purpose,
  including hosting forums for others, closed source.
- Releases are signed with cosign: `SHA256SUMS` and the image can be
  verified as the README describes. The image is `ofkindness/rustbb`, for
  amd64 and arm64.
- `rustbb --version` prints the version, the commit it was built from and
  the build date, and the server logs the same line when it starts.
- The footer shows the running version, for example "Powered by RustBB
  0.2.0". `RUSTBB_SHOW_VERSION=0` hides it.
- `rustbb licenses` prints the licenses of the open-source components built
  into the binary; every archive has them as `THIRD-PARTY-LICENSES` too.
- The static Linux binaries use the mimalloc allocator, which holds up
  better than musl's under concurrent load.
