# Changelog

What changed in each RustBB release, for the people who run a forum. Each
release says whether it migrates the database; a migrating release cannot be
rolled back without the backup taken before the upgrade.

A release tag `vX.Y.Z` needs a `## X.Y.Z` section here.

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
