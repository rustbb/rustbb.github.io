# Moving from phpBB or SMF

`rustbb import phpbb` brings a phpBB 3.2 or 3.3 forum into a new RustBB forum: its members, categories and forums, topics, posts, polls and attached files, and if you ask for them, private messages. Forums, topics and posts keep their numbers, so phpBB's old links lead to the same pages. Members get their accounts back with a claim code, because RustBB has no passwords. `rustbb import smf` does the same for SMF 1.1, 2.0 and 2.1: see [Moving from SMF](#moving-from-smf).

## What comes over

| From phpBB | In RustBB |
| --- | --- |
| Members who are active, or posted at least once | Accounts with the same role: founders and the Administrators group become administrators, Global moderators become moderators. A name RustBB cannot take as it is (letters other than Latin, spaces, fewer than 3 characters, or taken) is written in Latin letters, with `_` for anything else and a number if needed: `Иван Петров` becomes `Ivan_Petrov`. The name as it was becomes their [display name](moderation.md#display-names), which pages show, so posts still say `Иван Петров`; only when someone here already goes by that name does their "About me" say what it was instead. |
| Signatures | Signatures, cut to three lines and 300 characters ([Signatures](moderation.md#signatures)); the import counts those it cut |
| Ranks, and members' special ranks | Ranks ([Ranks](moderation.md#ranks)): by posts, and special ones given to the same members. Their images stay behind. |
| Uploaded avatars | Avatars, decoded and encoded again like members' own uploads |
| Birthdays | [Birthdays](configuration.md#members-and-who-is-online), with the year if one was given, shown on profiles and the front page as phpBB showed them |
| Whether a member takes mass email from administrators | Whether they take [messages to every member](moderation.md#messages-to-every-member) |
| Bans of accounts that are in force | Bans, with the reason that was shown to the member and the end date; not of an account phpBB excluded from bans |
| Bans of addresses that are in force: an address, or one with `*` for its end (`203.0.113.*`, `203.0.*.*`, `198.51.100.2*`) | Banned addresses (**Admin → Bans**, `rustbb ip list`), with the reason that was shown and the end date. A `*` becomes the fewest ranges (CIDR) that cover exactly the addresses it did: `203.0.113.*` is `203.0.113.0/24`, and `198.51.100.2*`, which also held `198.51.100.20` to `29` and `200` to `255`, is seven ranges. A ban that no few ranges cover exactly (a `*` in the middle, as in `203.*.113.7`, or in an IPv6 address), one wider than a ban here may be (/16 for IPv4), and one that holds an address phpBB excluded from bans (or may: an exclusion with a `*` in the middle counts as everything that starts as it does, and one with a `*` after hex digits alone, as in `2a02*`, as every IPv6 address too), or the address phpBB last saw for its founder, an administrator or an account it excluded from bans, stay behind, and the import counts them, with bans of email addresses. Excluded addresses themselves do not come over. |
| Categories, and the forums in them | Categories and forums, in the same order. A forum inside another forum stays inside it ([Subforums](moderation.md#subforums)); forums outside any category go into one called "Forums". Links come over as [forums that are links](moderation.md#forums-that-are-links), with how many times they were followed where phpBB counted it; a link to anything but an `https`, `http` or local address is left out, and the import counts it. |
| Forum rules | Each forum's [rules](configuration.md#the-forums-rules), with their formatting, above its topics; a link to rules elsewhere, which phpBB shows in their place, comes over as that link. phpBB keeps no rules for the whole board in its tables, so write those under **Admin → Settings**. |
| Who may read and post in each forum | From what the Guests and Registered users groups may do there: read by visitors, by members only, or by staff only; post topics, only reply, or neither. A locked forum takes posts from staff only. A forum members could not read is for staff and for the groups below that could read it. |
| Groups an administrator made that could read a forum members could not ("Can read forum", through a role or on its own, and never refused) | [Groups](moderation.md#groups), with their description and their members, but not members whose membership was still pending. A hidden group is not shown on its members' profiles. A comma in a name becomes a space, and a name taken already gets a number. Groups that could read nothing more than members could are left out. |
| Forum moderators | Moderators of those forums ([Moderation](moderation.md)) |
| Topics: sticky, announcements, global announcements, locked, how many times each was viewed | Topics: pinned, [pinned everywhere](moderation.md#announcements), locked, with their [views](moderation.md#how-often-a-topic-is-read) |
| Posts, with their formatting, quotes, code, lists and links | Posts in Markdown. Images from other sites stay images, which the forum fetches and shows itself ([Images from other sites](moderation.md#images-from-other-sites)); a forum imported by an earlier release has them as links. Colours, sizes and fonts are dropped; the text stays. The smilies phpBB comes with become emoji, the same as SMF's (`:)` 🙂, `:lol:` 😆, `:roll:` 🙄 and the others); smilies the forum added keep their code. A `[spoiler]` BBCode the forum added, as many do, becomes a [spoiler](moderation.md#spoilers), with its title if it had one (`[spoiler=title]`). |
| Edits | The time of the last edit and who made it, with its [reason](moderation.md#edit-history) if one was given |
| Soft-deleted posts | Deleted posts, which moderators still see, with who deleted them |
| Posts by guests and by deleted members | Posts by one account called `guest`, each starting with the name the guest gave; with `--name-accounts`, posts by an account for each name instead (see below) |
| Attached files | Images (JPEG, PNG, GIF, WebP) attached to the posts, decoded and encoded again, shown in the text where `[attachment=N]` put them ([attachments in the text](moderation.md#images-and-files)), under the post otherwise; PDFs, text, archives and office documents as they were, under the names they were uploaded with ([the types RustBB takes](moderation.md#images-and-files)). Others, files larger than `RUSTBB_UPLOAD_MAX_MB` (raise it for the import if you need them) and files that are not what their names say are left out and counted. |
| Polls | [Polls](moderation.md#polls) with their options in the same order, how many each member may choose, and their end. Members' votes come over; votes by guests and by accounts left out do not, so counts can be lower than phpBB showed. Votes stay anonymous. A poll keeps more than ten options, or an end further away than 90 days, if it had them. |
| Private messages, only with `--messages` | [Conversations](moderation.md#private-messages), one for each pair of members. A message to several members (two to nine who came over) is in a conversation of several of them all, titled with its subject, and replies to all of them follow it there; a message to more than nine is in the sender's conversation with each. Members it went to unseen (Bcc) are not shown to the others: each has it in their own conversation with its sender. It comes over for every member who still had it in phpBB, and for everyone it went to while its sender still had it. A subject starts the message in bold, unless it only replies to the one before ("Re: …"). Messages to or from accounts left out stay behind. |
| Foes | Blocks: neither can write to the other, as in phpBB |
| Friends | [Friends](moderation.md#friends), of members who came over, up to 500 a member |
| Moderators' notes on members (in phpBB's log) | [Notes on members](moderation.md#notes-on-members), on members who came over, with who wrote each and when; a note by someone left out has no writer. Each comes over whole, even past the 1,000 characters a new note may have. |
| Warnings moderators gave, with their reason (in phpBB's log) | [Warnings](moderation.md#warnings), on members who came over as members, with who gave each and when, about the post if it came over (in that post's forum); the member has seen them already, so they show no notice and send nothing. A warning by someone left out has nobody who gave it, and one whose entry phpBB's log no longer has comes without a reason. Warnings phpBB deleted stay behind, and so do those of moderators and administrators, who cannot be warned here. |
| The time limit on editing (`edit_time`, in minutes), and posts a moderator locked against editing | The same [time for editing posts](moderation.md#how-long-a-post-can-be-edited) under **Admin → Settings**, up to a year, and the same posts locked (a post that waited for approval comes without its lock) |
| Bookmarked topics | [Bookmarks](moderation.md#bookmarks) of each topic's first post, where the member and the topic came over |
| Custom profile fields members see (text, number, URL, dropdown), with members' values | [Profile fields](moderation.md#profile-fields), required and shown beside posts as in phpBB; a field for administrators only, of another kind (date, yes or no), a field past the 30 a forum keeps, or a value that does not fit stays behind and is counted. A name another field has already gets a number. |
| Word censoring | [Censored words](moderation.md#censored-words), with their replacements. A phrase of several words is left out and counted. |
| Saved drafts of replies and topics | [Drafts](moderation.md#drafts), in the topics and forums that came over: the newest for each place. They count as saved at the import, so they are kept 90 days from then. |
| Watched forums and topics (subscriptions) | [Watched](telegram.md#notifications) forums and topics, where both the member and the forum or topic came over. Notifications go to members who later sign in with Telegram or add an email address, and only for forums they may read here. |
| "Allow users to send you private messages" turned off | Private messages turned off under **Settings → Private messages** |

Left out: passwords and email addresses, IP addresses, private messages unless `--messages` asks for them, drafts of private messages, attachments of other types, inactive accounts that never posted, bots, rank images, other groups, permissions given to single members, bans of email addresses, and phpBB's logs other than notes on members and warnings. Topics and posts that waited for approval come over [waiting for a moderator](moderation.md#first-posts-that-wait-for-a-moderator) instead, with their attached files, under the reports, until approved or deleted. A board upgraded from phpBB 3.0 or 3.1 may still keep posts, signatures and private messages as those versions stored them, since phpBB converts them only bit by bit after an upgrade. They come over with their formatting as the others do: bold, italics, links, images (as links), quotes with their author, code and lists, with smilies as emoji as above and the links phpBB made of addresses as links. Underline, colours, sizes and BBCodes a forum added keep their text.

Everything imported counts as read, for everyone, private messages too.

Private messages are what members wrote to each other in confidence. Bring them over only if you have told the members you will, the way you tell them about the move; without `--messages` they stay in phpBB's dump.

### Accounts for guests' and deleted members' names

Posts by guests, and by members whose accounts were deleted on the old forum, keep only the name they were written under: phpBB and SMF delete the account and leave the name on the posts. By default they all come over under one account called `guest`, each starting with that name. With `--name-accounts`, each name gets an account of its own instead, named after it as members are (the name as written is its display name), with a note in its "About me" that says so; its posts and the topics it started are its own, without the name in front, and with `--messages` so are private messages from it. A name whose posts were all deleted on the old forum gets no account. The `guest` account is then made only if something is still left for it, such as a message to a deleted member, whose name the dump does not keep.

An account for a name is like a member's account nobody has claimed: it signs in with nothing until an administrator hands it over with a claim code (Admin → Users, or `rustbb user claim`). The dump cannot tell a guest from a deleted member, nor two people who wrote under the same name, so hand it over only to someone you know wrote those posts; with `--messages`, only to someone you know was that member, because the account holds the private messages a deleted member sent under that name too. A forum where many guests posted gets many such accounts; leave the option out there.

## 1. Export phpBB

Dump phpBB's database, with phpBB stopped or in its board-disabled mode so that nothing changes meanwhile:

```sh
mysqldump --default-character-set=utf8mb4 --single-transaction phpbb > phpbb.sql
```

Use the name of phpBB's database in place of `phpbb`; `mariadb-dump` takes the same options. A dump from phpMyAdmin (SQL format) works too. If phpBB's tables do not start with `phpbb_`, give the prefix with `--prefix`.

For avatars and attached files, also copy phpBB's directory, or at least its `files/` and `images/avatars/upload/` directories, keeping their places. Files are read only from inside the directory given with `--files`, and only plain files: a name in the dump that leads elsewhere, or a link out of the directory, is left out and counted, as a missing file is.

## 2. Try it

Import into a forum that has no forums or topics yet: a new one, before you set it up. The forum's administrator may already exist; their account stays as it is. Stop the forum while importing.

A dry run reads and checks everything, then changes nothing:

```sh
rustbb import phpbb phpbb.sql --files /path/to/phpbb --messages --dry-run
```

```text
412 members (37 with a new username, 36 of them keeping their name as display name; 1890 inactive accounts that never posted left out)
3 categories and 14 forums (2 not open to visitors)
2 groups with 31 members, who read 1 of those forums with staff: Admin, Groups
5210 topics and 61873 posts (204 more deleted)
38 polls with 1204 votes (57 by guests or members left out)
8812 private messages in 1630 conversations (95 to or from members left out)
21 foes, now blocked
2318 attached images and files, and 96 avatars (41 files left out)
dry run: nothing was changed
```

The names it makes up, "Forums" and "wrote:" in quotes, are in the forum's language (**Admin → Settings**).

## 3. Import

The same without `--dry-run`. The import is one transaction: it happens completely, or not at all. Run it with the forum's settings, like every [command](command-line.md); with systemd, copy the dump and phpBB's directory under `/var/lib/rustbb/` first, so the service's user can read them:

```sh
sudo cp -r phpbb.sql phpbb /var/lib/rustbb/
sudo chmod -R a+rX /var/lib/rustbb/phpbb.sql /var/lib/rustbb/phpbb
rustbb import phpbb /var/lib/rustbb/phpbb.sql --files /var/lib/rustbb/phpbb    # the alias from Command line
sudo rm -r /var/lib/rustbb/phpbb.sql /var/lib/rustbb/phpbb
```

In Docker, copy them into the container's volume and run `docker exec rustbb rustbb import phpbb ...` the same way.

Then start the forum, and check the forums' permissions under **Admin → Categories & forums**.

## 4. Members claim their accounts

Imported accounts have no way to sign in. To take over theirs, a member needs a claim code from an administrator:

- Under **Admin → Users**, an imported account nobody has claimed says so, with a **Claim code** button; or
- `rustbb user claim <username>`.

The moderation log records each code made. An imported administrator's account, which comes with the role, takes a code from the server only (`rustbb user claim`), as recovery codes for administrators do. A code works once, for 30 days; a new one replaces it. Send it to the member the way you reach them, such as phpBB's email or private messages before you switch. The member signs in to the forum with any way it offers (Telegram, an OpenID Connect provider, GitHub), and on the registration page enters the code under **Have a code from an administrator?** From then on that is how they sign in to their old account, with its name, posts and role; they can add more ways under **Settings → Sign-in**. Where the forum has an `https://` address, they can instead open **Have a code from an administrator?** on the login page, enter the code there, and make a passkey for the account ([Sign-in](sign-in.md#recovery-codes)). Claiming works whatever the registration mode, even when registration is closed.

## Old links

These phpBB addresses redirect to the same pages, permanently, so that search engines move their links over:

| phpBB | RustBB |
| --- | --- |
| `/viewtopic.php?t=12`, `/viewtopic.php?p=345` | `/t/12`, `/p/345` |
| `/viewforum.php?f=3` | `/f/3` |
| `/memberlist.php?mode=viewprofile&u=7` | the member's profile |
| `/memberlist.php` | the [member list](configuration.md#members-and-who-is-online) |
| `/search.php?author_id=7` ("Search user's posts"), `/search.php?author=name` | the member's posts, in [search](moderation.md#search) |
| `/search.php?keywords=words` | a search for them |
| `/download/file.php?id=9` | the attached image |
| `/index.php` | the front page |

If phpBB was at the same address as the new forum, nothing else is needed. If it was in a directory, such as `https://example.com/forum/`, have the web server pass that directory's addresses to RustBB without the directory; with Caddy, `handle_path /forum/* { reverse_proxy 127.0.0.1:8080 }`, and with Nginx, `location /forum/ { proxy_pass http://127.0.0.1:8080/; }`. On another domain, redirect the old domain's addresses to the new one, path and query string included.

## Moving from SMF

`rustbb import smf` brings a Simple Machines Forum 1.1, 2.0 or 2.1 into a new RustBB forum, as `rustbb import phpbb` does for phpBB, boards in windows-1251 included. Trying it, importing and claiming accounts go as above: [Try it](#2-try-it), [Import](#3-import) and [Members claim their accounts](#4-members-claim-their-accounts), with `smf` in place of `phpbb`.

### What comes over from SMF

| From SMF | In RustBB |
| --- | --- |
| Members who are activated, or posted at least once | Accounts, named after their display name (written in Latin letters when RustBB cannot take it, as for phpBB, and kept as it was for their RustBB display name). The Administrator group, as the main or an additional group, makes administrators; Global Moderator, moderators. |
| Signatures, uploaded avatars | Signatures, cut to fit as for phpBB; avatars |
| Birthdates | Birthdays, as for phpBB; one SMF kept without its year comes without it |
| Whether a member takes newsletters and announcements (SMF 1.1 and 2.0) | Whether they take [messages to every member](moderation.md#messages-to-every-member); SMF 2.1 keeps this among alert settings, which do not come over, so its members take them |
| Post-count groups | Ranks by posts, from the same number of posts ([Ranks](moderation.md#ranks)); their stars stay behind |
| Bans of accounts, in full ("cannot access the forum"), that are in force | Bans, with their reason and end |
| Bans of addresses in such ban groups: an address or a range (1.1 and 2.0: IPv4, each of its parts from a low to a high; 2.1: IPv4 or IPv6, from one address to another) | Banned addresses, as for phpBB, with their group's reason and end. SMF 1.1 and 2.0 match each part on its own, so `203.0.113-114.5` holds `203.0.113.5` and `203.0.114.5` only, two bans here; one that would take more than 64 ranges, or that holds an address SMF last saw for an administrator, whom SMF never kept out, stays behind and is counted, as are bans of host names and email addresses. |
| Categories and boards | Categories and forums, in the same order. A child board stays inside its parent ([Subforums](moderation.md#subforums)). Redirect boards come over as [forums that are links](moderation.md#forums-that-are-links), with how many times they were followed; the recycle bin is left out, topics in it too. |
| Who may see each board, and what members may do in its permission profile | Read by visitors (Guests may see it), by members only (Regular members may), or by staff only; post topics ("Post new topics"), only reply ("Post replies to any topic"), or neither. In SMF 1.1, a board's permission mode counts too: "Reply only" boards take replies only, "Read only" boards posts from staff only. A board members could not see is for staff and for the groups below that could see it. |
| Membergroups that could see a board members could not (in its "Groups allowed", and not in its "Groups denied") | Groups, as for phpBB, with the members who had them as their main or an additional group. Groups that go by post count, and groups denied the board, are left out; a hidden group is not shown on its members' profiles. A member of a group that could see the board reads it here even if another of their groups was denied it. |
| Board moderators, and 2.1's moderator groups | Moderators of those forums |
| Topics: sticky, locked, how many times each was viewed | Topics: pinned, locked, with their [views](moderation.md#how-often-a-topic-is-read). A topic's title is its first post's subject; other posts' subjects ("Re: …") are dropped. |
| Posts, with their BBCode | Posts in Markdown, as for phpBB. SMF's default smileys become emoji in posts that had smileys on. The usual mods' `[spoiler]` and `[spoiler=title]` become [spoilers](moderation.md#spoilers); other tags SMF does not know, such as other mods', and tags never closed stay as they were typed. |
| Edits | The time of the last edit and who made it; 2.1's reason for it, as for phpBB |
| Posts by guests and by deleted members | Posts by the `guest` account, each starting with the name the guest gave; with `--name-accounts`, posts by an account for each name instead |
| Attached files, in every attachment directory | Files attached to the posts, as for phpBB. SMF 1.1's files come over too, under the names 1.1 gave them, encrypted or not, and so do 1.1's files in a board upgraded to 2.0 or 2.1 since. SMF 2.1's `[attach id=N]` shows one in the text where it was. |
| Polls | Polls, as for phpBB; a poll whose voting was locked closes at its topic's last post, and one with fewer than two options is left out |
| Private messages, only with `--messages` | Conversations, as for phpBB. Unlike phpBB's, messages from or to a member whose account was deleted come over as SMF still showed them, in a conversation with the `guest` account; one from a deleted member starts with the name SMF kept, or with `--name-accounts` comes from the account for that name. Only messages between two deleted members are left out. |
| 2.1's drafts of replies and topics | Drafts, as for phpBB |
| Notifications of boards and topics | Watched forums and topics, as for phpBB |
| 2.1's likes of posts | [Reactions](moderation.md#reactions): a 👍 from each member who liked a post, with the time they did. Likes of anything else, and karma, stay behind. |
| Warnings (2.0 and 2.1) | Warnings, as for phpBB, with their reason and who gave them. SMF keeps no post with a warning, so none is about a post, and only global moderators and administrators see them on the profile. An entry that lowered a member's warning level is not a warning and stays behind, and so do the warning level itself and the notes and templates SMF keeps beside them. |
| The time limit on editing (`edit_disable_time`, in minutes) | The same time for editing posts, as for phpBB |
| Censored words (`censor_vulgar`, `censor_proper`) | Censored words, each with the replacement on the same line, as for phpBB; a line with none shows asterisks. RustBB always matches whole words, without regard to case. |
| Ignore lists | Blocks. A member who ignored everyone, or (2.1) took messages only from administrators, has private messages turned off. |
| Buddy lists | [Friends](moderation.md#friends), of members who came over; a member who took messages only from buddies takes them from friends only. |
| Custom profile fields everyone sees (2.0 and 2.1: text and choices), with members' values | [Profile fields](moderation.md#profile-fields), as for phpBB; check boxes stay behind |

Left out, besides what phpBB leaves out: the recycle bin, karma, and the registration agreement, which SMF keeps in a file rather than in its tables (write it as [the forum's rules](configuration.md#the-forums-rules)). Topics and replies that waited for approval come over waiting for a moderator with their attachments, as from phpBB; the other posts of a topic that waited stay behind with it. SMF 1.1 had no approval, so everything there comes over.

### Character sets

SMF before 2.1 stored text in the language's character set: a Russian board installed with the `russian` language (not `russian-utf8`) is in windows-1251, usually in tables MySQL calls `latin1`. RustBB reads such a board however it was dumped:

- `mysqldump --default-character-set=latin1` keeps the bytes as they are, which is the cleanest dump of such tables;
- `--default-character-set=utf8mb4` turns each byte into a character, so the dump shows `Ïðèâåò` where SMF showed `Привет`: RustBB turns it back.

A board in UTF-8 (every 2.1 board, and 2.0 boards installed with UTF-8) needs nothing special. SMF 2.0 says nothing about its character set unless it is UTF-8, so RustBB takes text that is not UTF-8 for windows-1251; for a Western board in windows-1252 (ISO-8859-1), add `--charset windows-1252`. A dry run says which it used, shows a few names and titles, and warns when text still looks garbled:

```text
text read as windows-1251; for example: Иван Петров, Мария, Olga, Новости, Привет, мир
3 posts of unapproved topics and 12 topics in the recycle bin left out
```

### Exporting SMF

```sh
mysqldump --default-character-set=latin1 --single-transaction smf > smf.sql     # SMF 2.0 in windows-1251
mysqldump --default-character-set=utf8mb4 --single-transaction smf > smf.sql    # a board in UTF-8
```

Copy SMF's `attachments` directory too, with any others **Admin → Configuration → Attachments** lists, and `custom_avatar` if avatars were kept there; give SMF's directory with `--files`. RustBB looks for each directory where SMF had it, if that is inside `--files`, then under `--files` by its name.

### SMF's old links

SMF's addresses go through `/index.php`, which RustBB answers for both forums. They redirect permanently:

| SMF | RustBB |
| --- | --- |
| `/index.php?topic=12.0`, `?topic=12.40` | `/t/12` |
| `/index.php?topic=12.msg345#msg345`, `?msg=345` | `/p/345` |
| `/index.php?board=3.0` | `/f/3` |
| `/index.php?action=profile;u=7` | the member's profile |
| `/index.php?action=profile;area=showposts;u=7` | the member's posts, in [search](moderation.md#search) |
| `/index.php?action=search` | the search page |
| `/index.php?action=mlist` | the member list |
| `/index.php?action=dlattach;topic=12.0;attach=9` | the attached image |
| `/index.php/topic,12.0.html`, `/index.php/board,3.0.html` | the same, from SMF's search-engine-friendly addresses |
| anything else on `/index.php` | the front page |

As for phpBB, have the web server pass SMF's old directory, or its old domain, to RustBB.
