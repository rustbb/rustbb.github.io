# Security

What RustBB does to protect a forum and its members, and what is left to the operator.

## Accounts and sessions

- There are no passwords to leak. Members sign in with Telegram, whose signature RustBB checks on every login ([Telegram](telegram.md#how-sign-in-is-checked)), with an OpenID Connect provider or GitHub through the authorization code flow with PKCE, or with passkeys: see [Sign-in](sign-in.md#how-sign-in-is-checked). Signing up with a passkey alone is off unless an administrator turns it on, since such accounts have nothing else behind them.
- Email, when the operator sets it up, is only for notifications, never for signing in, so a member's mailbox cannot open their account. RustBB's SMTP client uses STARTTLS or TLS with the server's certificate checked, and sends unencrypted only to a mail server on the same machine ([Email](email.md)). An address gets nothing until its owner follows the link sent to it, and every email can stop them all with one click.
- An administrator can make a recovery code for any account, with which its holder adds a way to sign in to it ([Sign-in](sign-in.md#recovery-codes)): it works once, for 7 days, and the moderation log records who made it.
- Sessions are rows in the database. The cookie holds only a random token and is `HttpOnly`, `SameSite=Lax`, and `Secure` when `RUSTBB_BASE_URL` is `https://`. Banning a user ends their sessions. Members see where they are signed in under **Settings → Sessions**, and end any of those sessions, or all but the current one.
- Administrators ban members for a time or for good, with a reason the member is shown, and ban addresses or ranges of addresses: nobody from those can use the forum (Admin → Bans, or [`rustbb user ban` and `rustbb ip ban`](command-line.md)). Bans never apply to the server's own address, where a web server in front connects from, and an administrator cannot ban the address they use.
- Logins, registrations and posting are rate limited per visitor: per address for IPv4, and per /64 for IPv6, which one subscriber usually has whole. Banning a member's last address bans its /64 the same way. Behind a web server, set `RUSTBB_TRUST_PROXY=1` so the limits see visitors' addresses (see [Configuration](configuration.md)).

## Requests and pages

- Cross-site request forgery is blocked by `SameSite=Lax` cookies and a check of the `Sec-Fetch-Site` header (or `Origin`) on every request that changes something.
- Templates escape everything by default. Posts are Markdown, sanitized with [ammonia](https://github.com/rust-ammonia/ammonia); images are removed.
- Uploaded images are decoded within limits on their size and the memory they take, and encoded again, so only their pixels are kept.
- Other attached files are taken only from a list of document, text and archive types, never HTML, SVG, XML or scripts, and only if they begin as their type does. They are served as downloads only (`Content-Disposition: attachment`), with `nosniff` and a sandboxing Content-Security-Policy, under names cleaned of paths, control characters and the characters that reverse text.
- A strict Content-Security-Policy allows scripts and styles only from the forum itself, plus `telegram.org` for the login widget, and no other site may show the forum in a frame.

## Data

- [Privacy](privacy.md) lists everything RustBB stores about members, and how they download it or delete their account.
- The request log records paths only, never query strings, so login data and codes never reach log files.
- RustBB sends nothing about the forum or its members to its author. It talks to `api.telegram.org` only to send the bot messages described in [Telegram](telegram.md#requests), to the OpenID Connect providers and GitHub you set up, only while someone signs in, to the push services of members' browsers when they turn on [browser push](moderation.md#notifications-in-the-browser), only at those services' own HTTPS addresses (Google's, Mozilla's, Apple's and Microsoft's), never one on your own network, with what it sends encrypted to the browser; and, if you turn the [update check](upgrading.md#learning-of-new-releases) on, to GitHub once a day for the newest release's version, sending nothing about the forum.

## Reporting a vulnerability

Report it privately, never in a public issue: on the [rustbb/releases](https://github.com/rustbb/releases) repository's **Security** tab, choose **Report a vulnerability**. Its [security policy](https://github.com/rustbb/releases/blob/main/SECURITY.md) says what to include, how soon you hear back, and how fixes are released. A release that fixes a vulnerability says so in the [changelog](changelog.md).

## Reviews

Before 1.0, an external reviewer examines sign-in, sessions, permissions, sanitization, uploads, the admin area and the phpBB importer. When the review is done, this section names who reviewed which version, and what they found and in which release it was fixed.

Ahead of it, RustBB's developers reviewed 0.7.0's sign-in, sessions, permissions, sanitization, requests and uploads themselves, and fuzzed its parsers, in November 2026. What they found is fixed in 0.7.1:

| Severity | Found | Fixed |
| --- | --- | --- |
| Medium | A copy of a Telegram login address, from a shared computer's history say, could be used again within fifteen minutes: to register that Telegram account as one's own, or, once its owner had registered, to sign in as them. | Each Telegram login works once, whatever it leads to, and only in the browser the forum showed the widget to; a second registration form for an account registered meanwhile signs nobody in. |
| Medium | A few bytes of image could ask for a canvas of 12,000 by 12,000 pixels, which took about a gigabyte of memory to decode, enough to stop a forum on a small server. | The memory an image needs is checked before it is decoded, against a lower limit. |
| Low | Another site could start adding an account at a provider to a signed-in member's, without asking them. | Adding one at once takes the button in Settings; any other way asks first. |
| Low | Any site could sign a visitor into its own account by sending them to a Telegram login made elsewhere. | As for the first one. |
| Low | Visitors with IPv6 could change addresses within their network to get round rate limits and address bans. | Limits and bans of a member's last address count the /64. |
| Low | A busy forum's rate limiter could forget the hourly limits early. | Each limit keeps its own hours. |
| Low | The moderation log could show forum moderators the name of a staff-only forum a topic was moved from, and a member's data the name of one their topic was moved into. | Neither names a forum the reader may not read. |
| Low | A moderator who had lost the role could still get the bot's message about a report queued before. | Messages about reports go only to those who still moderate. |
| Low | A poll's author could change or delete it in a locked topic, and delete their topic together with others' votes in its poll. | Neither, as for their posts. |
| Info | A copied passkey used at the same moment as the original could pass the use-count check; a Telegram field with a line break in it could pass for others; only the first `X-Forwarded-For` line was read. | Fixed. |

In November 2026 they reviewed again what came after 0.7.0: signing up with a passkey alone and recovery codes, email, `rustbb settings`, viewing the forum as a member, backups, restoring and off-site copies, new members' limits, posts that wait for a moderator, and removing spammers; and fuzzed the off-site copies' format and the storage's listings. What they found is fixed in 0.10.0:

| Severity | Found | Fixed |
| --- | --- | --- |
| Medium | A new member could still post links, written so that the check missed them: protocol-relative (`//site`), with entities or escapes, by reference, or as HTML split over lines. | The check also looks at what the text renders to, and refuses any link that leaves the forum. |
| Medium | An administrator could make a recovery code for another administrator's account, and with it sign in as them; a code also stayed usable after its member signed in again. | The browser makes none for an administrator (the server's `rustbb user recover` still can), and a member's code ends when they sign in. |
| Medium | Backup copies, which hold sessions and email addresses, were written readable by every account on the server. | Copies, their directory and what restoring writes are readable by the forum's own account only. |
| Low | Uploading or removing the logo wrote back the switch for viewing as a member as the running server last knew it, which could turn it on again in the minute after the server turned it off. | What the forum saves keeps that switch as stored. |
| Low | A reply that waited for a moderator kept its old forum when its topic moved: that forum's moderators saw the topic and could approve the reply into a forum they do not moderate. | Waiting replies follow their topic, on moves and merges, and are checked against its forum now. |
| Low | A forum moderator approving a post trusted its author everywhere. | Only a moderator of every forum's approval trusts. |
| Low | Two moderators acting on one waiting post at once could publish a post another had deleted, or publish it twice. | Approving and deleting check again under the lock; approving refuses a post whose author may no longer post there. |
| Low | Confirmation emails could be sent to any address over and over, from accounts made with a passkey alone. | At most three a day to one address, and fifty an hour from the forum. |
| Low | The links in emails carried their token in a path the request log recorded. | The log leaves the token out. |
| Low | A forum's name with a comma or angle brackets made the email's sender two addresses, or another one. | The sender's name is always quoted. |
| Low | A storage endpoint could hold the backups up for ever on a quiet connection, list for ever, or send a restore more than it can hold; it could also redirect the requests elsewhere, and a user name in the endpoint's address could send copies to another host over plain HTTP. | Time limits on every transfer, no redirects, a limit to listings and to images fetched back, and no user name in the address. |
| Low | A copy dated ahead of the clock stopped the backups, silently, until that date. | Such a copy does not count as recent, and Admin and `rustbb check` say so. |
| Info | An off-site copy's header could hold any number of stanzas. | A header is limited in size. |

In November 2026 they reviewed a third time what came after that: member groups and the importers' groups, the member list and who is online, bookmarks, drafts, blocking, warnings and the time out from posting; and fuzzed RustBB's own dates, which backups' and off-site copies' names are read back with. What they found is fixed in 0.10.0:

| Severity | Found | Fixed |
| --- | --- | --- |
| Medium | The old address of a topic merged into one in a forum the visitor could not read redirected there, giving away that topic's number and the start of its title, page by page, feed by feed. | A merged topic's old addresses lead on only for those who may read where it went; for others they are not found. |
| Medium | An administrator viewing the forum as a member saw the start of the member's unsent private message in their drafts, and all of it on the new message form. | Message drafts are left out while viewing as a member, as private messages are. |
| Medium | A member timed out from posting could still change their "About me" and their avatar, which others see next to every post of theirs. | Neither changes during a time out; removing the avatar and the other settings still do. |
| Low | The importers let members of a group into a forum the source forum kept them out of: phpBB's NEVER from another of their groups, SMF's board refusing another of their groups. | Such a member is left out of the group. |
| Low | A member's data export named topics they could no longer read, which a split or a merge had moved their posts, reads, watches or notifications into. | A topic's title is in it only where they may read the topic. |
| Low | A page left open kept telling its reader of new replies in a topic after they lost the right to read it (left a group, or the topic moved). | The stream checks, at each reply, that its reader may still read the topic. |
| Low | The moderation log named a topic merged or split from another forum for staff, or for other groups, to the receiving forum's moderators. | A restricted topic is named only in its own forum's entries. |
| Low | A warning stayed with the forum its post was in when it was given, through moves and merges; a warned member later made a moderator could withdraw their own; and the target's role was checked before the write. | A warning follows its post; nobody withdraws their own; warnings and time outs check the member again as they are written. |
| Low | Drafts had no limit: a member could fill the database with one for every topic, as fast as they liked. | 120 saves in ten minutes, and 200 drafts a member, the oldest going first. |
| Low | A notification queued before a member blocked its author was still sent. | Blocks are checked again when a notification goes. |
| Low | Deleting an account left a time out's reason, and who gave it, on the account. | Deleting an account clears them. |
| Low | Visitors with IPv6 counted once per address in who is online, so one subscriber could pass for thousands and fill the count. | Visitors count by network, as rate limits do: an IPv6 /64 is one. |

In November 2026 they reviewed a fourth time what came after that: watching forums, censored words, signatures, subforums, New posts and Unanswered, ranks, deleted topics, and the accounts the importers make for names; and fuzzed censored words. What they found is fixed in 0.10.0:

| Severity | Found | Fixed |
| --- | --- | --- |
| Low | A reply sent while a moderator deleted its topic was saved in the deleted topic, and so was a split or merge into one; search then showed the reply with the topic's title, and its files and bookmarks stayed open to readers. | Replying, splitting and merging check the topics again as they write; search, files and bookmarks leave out what is in a deleted topic as well. |
| Low | A member's data export and drafts named topics a moderator had deleted, for the 30 days they are kept. | Neither names a deleted topic; a draft for one comes back if it is restored. |
| Low | Censored words were not replaced in raw HTML, in `title` attributes, or in a word split by a comment or by characters that show nothing. | Words are replaced again in what the sanitizer keeps, `title` attributes included, and invisible characters no longer split them. |
| Low | A list of many words with `*` made each long post take tens of milliseconds to show, on every view. | Words without `*` are looked up at once, and the others are tried only where their first and last letters fit. |
| Low | A signature's three lines could be made as tall as one liked with raw HTML (line breaks, paragraphs, list items) or a horizontal rule's `size`. | A signature keeps only inline formatting written as HTML and is never taller than a few lines; rules take no size or width anywhere. |
| Low | A forum whose import dump made forums each other's parents, or a forum its own, vanished from the front page with its subforums. | The forum that would close a loop stays at the top of its category. |
| Low | With accounts for names, a forum with more than a thousand names in other scripts could not be imported, and names whose posts were all deleted there got accounts. | Names are numbered until one is free; a deleted post makes no account. |
| Low | Claim codes were not in the moderation log, and any administrator could make one for an imported administrator and take over the account, role included. | The log records each code; an imported administrator's is made on the server only. |
| Info | Moving two forums inside each other at once could make a loop; clearing a signature checked its author before the lock; rank images were not served; a draft's topic title was not censored. | Fixed. |

In November 2026 they reviewed a fifth time what came after that: announcements in every forum, moderating many topics at once, advanced search, conversations of several, display names, friends, profile fields, the daily digest, and what the importers bring of them; and fuzzed profile-field values and display names. What they found is fixed in 0.10.0:

| Severity | Found | Fixed |
| --- | --- | --- |
| Medium | A display name could look exactly like another member's name: a letter from another script (Greek capital Nu for N), fullwidth or mathematical letters, I for l, or a character that shows nothing (a variation selector). | Names are compared in compatibility form, with those letters and i, l, 1 and 0, o taken as one, and such characters and `@` are refused. Names kept already are compared the new way. |
| Medium | Importing a phpBB or SMF message sent to several with some unseen (Bcc) put them all in one conversation, which showed the unseen ones to the others. | Those sent unseen have the message in their own conversation with its author. |
| Medium | The importers read any file a dump named, with `--files`: an absolute path or `..` in an attachment's or avatar's name, a directory elsewhere on the server, or a link out of the files directory could put a server file in a public post; a device or a huge file could stop the import. | Files are read only from inside the directory given, links followed, only plain files, and images up to 64 MB. |
| Low | In a conversation of several, whoever brought a member in was checked against them, but nobody else was: a member could end up writing to someone who blocks them, or who takes messages from friends only. | A newcomer must suit every member, both ways; messages by a member one blocks are folded. |
| Low | A member added to a conversation later could report a message from before they joined, which showed it to moderators and kept the conversation. | Only messages they can read can be reported. |
| Low | The New message form looked up every name it was given before counting them, so one request could cost seconds. | More names than a conversation holds are refused first, and each name is looked up once. |
| Low | Topics by an author, for All posts with titles only, had no index: each such search read every topic, for visitors too. | An index (migration 0049). |
| Low | Moving, locking or pinning a topic did not check again, once its turn came, that another moderator had not moved or deleted it meanwhile, as moderating many topics does. | They check again. |
| Low | A new member's display name could be a link or a web address, shown beside every post and made a link by mail programs and Telegram, which "About me" and signatures do not allow before trust. | Such a name waits for trust. |
| Low | A required profile field holding a link kept a new member from posting for good: they could not add a link until trusted, nor post to be trusted. | Required links are asked for once a member is trusted. |
| Low | An administrator viewing the forum as a member saw whom the member calls a friend. | Nobody else sees it. |
| Low | Profile field values could hold control characters and ones that turn the text around them. | They are refused. |
| Low | Imported usernames were checked against other usernames but not against display names, so two imported accounts could show the same name. | A username is not anyone's display name either. |
| Low | An import made any number of profile fields, with the same names, invisible characters and repeated choices, and any number of friends for one member. | The administrators' form's limits apply: 30 fields, names once, 500 friends. |
| Info | A deleted announcement, restored by a moderator of its forum alone, was announced everywhere again; search and the announcements' list showed members one blocks; a member with over a thousand waiting notifications got several digests at once; an import kept a member's like of their own post. | Restoring leaves it pinned in its forum; search leaves such members out and the list marks them; the rest goes with the one digest; the like stays behind. |

In November 2026 they reviewed a sixth time what came after that: spoilers, notifications on the forum, browser push, the forum as an app, moderators' notes on members, and what the importers bring of smilies, phpBB 3.0's and 3.1's formatting and phpBB's notes; and fuzzed spoilers and PHP's serialized data. What they found is fixed in 0.10.0:

| Severity | Found | Fixed |
| --- | --- | --- |
| Low | Signing out, or ending a session under Sessions, left the browser subscribed to push: whoever used a shared computer next saw the member's notifications, titles from private forums and, for a moderator, reports. | A browser gets notifications only while it is signed in as the member who asked for them (migration 0054); those kept before are removed, and their members press **Notify this browser** again. |
| Low | Sending to a push service followed redirects, to any address, the forum's own network included. | A redirect is an answer, which refuses the message. |
| Low | The moderation log showed a moderator the notes other staff wrote about them, and who wrote each, which their profile and their data export do not. | Notes about the reader are left out of the log they read. |
| Low | A line under the bell about a topic could name, count and lead to a reply by someone the member blocks, once the reply before it was deleted; blocking the author of a line's first reply hid the replies after it too. | A line counts and leads to replies by members one does not block, whoever wrote the first. |
| Low | A member who left a conversation of several and was brought back learned from the bell how many messages were written while they were away. | Leaving takes the member's lines about it; a line counts only messages written since the member last joined. |
| Low | An imported spoiler within bold, italics, a link, a list item or a table cell, or one whose text ended in `>`, showed its text. | It is written as a spoiler within a line, which those take; one of several paragraphs stays a block. |
| Low | Text the page hides showed in link previews, search results, excerpts and feeds: a `<details>` within a line, a `<span>` with the spoiler's class, and what came after a comment that looked like a closing tag. | They are left out, as other spoilers are. |
| Low | A post with many thousands of spoiler marks, code spans or words cost time that grew with their square, on every view. | Rendering costs what the post's length does. |
| Low | A hostile dump could make the importers take hours (brackets or smilies that never close) or overflow the stack (tags nested a hundred thousand deep). | Searches are bounded, and tags nest at most 64 deep, deeper ones kept as text. |
| Info | A push notification's click went to the first link to the forum in its text, which could be one in a topic's title or a report's reason; a key off the curve, or an address with a capital or a port, made a subscription that could never be sent to; messages by someone a member blocks were counted under the bell in a conversation; the characters that stand for spoilers' marks, written as references (`&#xE000;`, with or without the `;`), made marks; **Quote** of a spoiler holding `!<` showed what followed; an imported spoiler's title with a blank line ended early. | The click goes where the forum's own link does; such keys are refused and the address's origin is written as browsers do; messages by members one blocks are not counted; references become U+FFFD; **Quote** escapes it; titles are one line. |

In November 2026 they reviewed a seventh time what came after that: signing in by email, the forum's statistics and birthdays, attachments placed in the text, forums that are links, how often a topic is read, and messages to every member; and fuzzed links' addresses, birthdays and the renumbering of attachments. What they found is fixed in 0.10.0:

| Severity | Found | Fixed |
| --- | --- | --- |
| Low | Three requests an hour naming a member's address, from one network, used up its links for the hour: the member could not sign in by email while it went on, and `you+1@`, `you+2@` and so on each had links of their own. | A mailbox counts once whatever its `+tag`, each network has its own share of a mailbox's links, and the mailbox's own limits are wider than that share. |
| Low | Administrators saw the address members sign in with by email, under Admin → Users and while viewing the forum as them, which the privacy page says nobody else sees. | They see that the member signs in by email, not the address. |
| Low | An administrator viewing the forum as a member saw the birthday the member hides, on their profile and under Settings. | A hidden birthday stays hidden from them too. |
| Low | A phpBB forum that showed no birthdays made every imported birthday public, date and age. | Imported birthdays are shown only where phpBB showed birthdays. |
| Low | Following a link wrote to the database every time, crawlers' visits included, and a hostile dump's count could make the front page fail once it was followed. | A link counts once an hour for each member or network, not for crawlers, and counts stop well within SQLite's integers. |
| Low | One visitor with many addresses could fill the memory that counts topic views, and stop all counting for an hour, members' too; an IPv6 network counted as thousands of readers. | Members and visitors count in rooms of their own, and an IPv6 visitor counts by their /48. |
| Low | The moderation log showed global moderators the subject of a message administrators sent a group of their own. | Messages to members are in the log for administrators. |
| Info | A topic's view count moved the moment someone opened it, which told its author when it was read; a large message to members held up every other notification for hours; one of emoji could be too long for Telegram; a member's data export left such a message's link empty; a new topic waiting for a moderator could be approved into a forum that had become a link; sign-in links' tokens were in the request log; a sign-in link followed after signing in did not make the address where mail goes, and a new address kept the old one's unsubscribe link; the box to show one's birthday came ticked; the age shown on 28 February for a birthday on 29 February was a year short; a member's raw HTML could show one of the forum's own images; naming an attachment twice for removal, or numbers from elsewhere, could take a count below nothing; and a link's path could hold letters other than ASCII, which a redirect's header does not (found by fuzzing). | Pages show the counts written each minute; such a message goes a few batches at a time between the rest; it is cut as Telegram counts; the export links it; a waiting topic keeps a forum from becoming a link and is not approved into one; the log leaves tokens out; the address becomes where mail goes, with a link of its own; the box starts empty; the age counts from the 28th; only the images the forum writes itself show; each attachment counts once; a link's address is ASCII, other letters percent-encoded. |

In December 2026 they reviewed an eighth time what came after that: warnings and bookmarks from phpBB and SMF, why a post was edited, sorting a forum's topics, banned addresses from phpBB and SMF, and the time limit on editing and the lock on a post; and fuzzed what an address excluded from bans covers, IPv6 included. What they found is fixed in 0.10.0:

| Severity | Found | Fixed |
| --- | --- | --- |
| Low | A member could still change the poll of their topic after the time for editing its first post had passed, or after a moderator locked that post against their edits. | A poll changes only while its author may edit the post it belongs to; closing or deleting it, which takes away, is not limited, as deleting a post is not. |
| Low | An edit that only added or removed an attachment replaced who had last edited the post, and why, without keeping them in the history: a member could put their name over a moderator's edit and its reason. | Every edit that changes who wrote the post or why keeps the version before it. |
| Low | An import could ban the addresses phpBB's founder, its administrators and the accounts it excluded from bans had last come from, or SMF's administrators, whom neither forum checked against bans, so they could not sign in; and an account phpBB excluded from bans came over banned if it was also banned. | A ban that would cover such an address stays behind and is counted; an excluded account is not banned. |
| Low | An address phpBB excluded from bans with a `*` after hex digits (`2a02*`, `2*`, or `*` alone) matched IPv6 addresses there, which a ban here could still cover. | It covers them here too (found while reviewing, then made part of the `ban_address` fuzz target). |
| Low | A member's data export said why a moderator edited their post, though the post had moved where they can no longer read it. | It says so only where the topic is theirs to read, as it does the topic's title. |
| Low | Each sorted or narrowed list of a forum's topics is an address of its own, each page of which sorts all the forum's topics: crawlers could walk every order. | Those lists ask not to be indexed; the forum's own list stays the one to index. |
| Info | A reason for an edit could hold the characters that turn the text after it around; members could still edit their posts in a forum closed to their replies, as a locked phpBB forum comes over; an edit that changed only its reason was not saved; and an exclusion from bans that phpBB had let end still kept bans behind. | Those characters are left out of a reason; members edit where they may still reply (and delete as before); a reason alone is an edit; an exclusion counts until its end, as a ban does. |

## The operator's part

- Serve the forum over HTTPS, with a web server in front: [Deployment](deployment.md#a-web-server-in-front).
- Keep the database file private (the systemd unit and the image do), and back it up: it holds every account and post.
- Upgrade when a release fixes a security issue: the [changelog](changelog.md) says so.
