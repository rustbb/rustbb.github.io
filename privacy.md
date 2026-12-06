# Privacy

What RustBB stores about the people who use a forum, why, for how long, and how members get a copy of it or delete it. Operators can use this page to write their forum's privacy notice; under the GDPR, the operator of a forum is the controller of its data, and RustBB is software they run.

## What is stored

Everything is in the one SQLite database (`RUSTBB_DATABASE_PATH`), and in the backups made of it.

### Members

| Data | Where it comes from | Why | Kept until |
| --- | --- | --- | --- |
| For each account they sign in with ([Sign-in](sign-in.md)): the provider (Telegram, GitHub, an OpenID Connect provider's address, or email) and the account's id there (for email, the address) | The provider, at sign-in | Recognizing the member at the next sign-in | They remove it under Settings → Sign-in, or the account is deleted |
| With it, a name to tell the account by: the Telegram or GitHub username, or for OpenID Connect the email address (or else the provider's username), if the provider gives one; when it was added and last used | The provider, at every sign-in | Shown to the member under Settings → Sign-in, and to administrators; invitations for a Telegram username | As above |
| Passkeys: the public key, its id, a use count, the browser and system it was made on, when it was added and last used | The member's device, when they add it | Signing in with it; spotting a copied key | They remove it under Settings → Sign-in, or the account is deleted |
| Forum username | Chosen at registration | Profile links, @mentions, signing in; shown on their profile | The account is deleted |
| When they accepted [the forum's rules](configuration.md#the-forums-rules), if there were any when they joined | The member, joining | Showing they accepted the rules | The account is deleted |
| Display name, if they chose one | The member, under Settings; an import gives the name they had on the old forum | Shown with their posts, on their profile and in notifications, in place of the username | They change or empty it, or the account is deleted |
| Role; a special rank; a ban, with its reason, who set it, when, and when it ends | Administrators | Permissions; the rank shown beside their posts; telling a banned member why | The ban is lifted or ends (an ended ban is cleared at their next sign-in), or the account is deleted |
| The groups they are in, and when they were added | Administrators | Opening forums to them; their profile shows each group to them, and to others only if the group is shown | They are taken out, the group is deleted, or the account is deleted |
| "About me" text | The member, under Settings | Their public profile | They change it, or the account is deleted |
| Birthday, with or without the year, and whether others see it | The member, under Settings; an import brings the one they had on the old forum | Shown on their profile and, on the day, on the front page, if they choose | They remove it, or the account is deleted |
| Signature, and whether they show others' signatures | The member, under Settings | Shown under each of their posts in topics | They change it, a forum's moderator clears it (the moderation log keeps what it said), or the account is deleted |
| Their language, if they chose one | The member, under Settings | Pages and bot messages in it | They change it, or the account is deleted |
| Whether they are left out of who is online | The member, under Settings | The front page's who is online, which shows members whose sessions were used in the last 15 minutes ([Members and who is online](configuration.md#members-and-who-is-online)) | They change it, or the account is deleted |
| When they registered, when they last signed in, when Telegram signed their last login | The forum | Profiles ("Joined", "Last seen"); refusing a replayed Telegram login | The account is deleted (the registration date stays, without anything else) |
| Topics and posts, with their times and edits | The member | The forum's content | Deleted by a moderator (a topic a moderator deletes is kept 30 days, hidden, so that it can be restored) or with the account (see below) |
| What they have read: up to which post, in each topic they opened, in each forum they marked read, and overall | The forum, as they read | Showing what is new to them | Replaced as they read on; "mark read" removes the marks it covers; deleting the account removes them |
| Their avatar, and images they attach to posts: the image only, decoded and encoded again, so the original file's EXIF (where a photo was taken, the camera and its serial number), comments and anything else in it are gone; its size and when it was added | The member | Showing them | They remove the avatar or the image (editing the post), or the post is erased; the avatar goes with the account |
| Other files they attach to posts (PDFs, text, archives, office documents): the file as it came, with whatever it holds (a document's author, for one), the name it had, its size and when it was added | The member | Offering them for download to those who may read the post | They remove the file (editing the post), or the post is erased |
| A search index of topic titles and post text | Built from the topics and posts | Search | With the text it indexes: an edited post is indexed again, an erased one leaves the index |
| The earlier versions of their edited posts, who wrote each and when, and why if the edit said | The member, or a moderator who edited the post | Edit history, for the author and the forum's moderators | With the post; erasing their posts erases these too |
| Who deleted a post, and when | The member deleting their own post, or the moderator deleting someone's | Shown to the forum's moderators on the topic and in the post's history; the author's data export says only whether they or a moderator deleted it | With the post; a deleted account in it shows as "deleted account" |
| A time out from posting: until when, the reason, and who gave it | A moderator everywhere or an administrator, or the operator on the server | Keeping the member from writing until then, and telling them why | It ends, or is ended early (then all three are cleared), or the account is deleted |
| Warnings a moderator gave them: the post, the reason, who gave it, when, when they read it, and whether and by whom it was withdrawn | A moderator of the forum, with **Warn** | Telling the member, who sees their warnings (without who gave them) under Settings; the forum's moderators see them on the profile | The account is deleted; a withdrawn warning stays, marked |
| Notes the forum's moderators and administrators wrote about them: the text, who wrote it, and when | A moderator of a forum or an administrator, on the member's profile; an import brings phpBB's | Telling the forum's moderators and administrators what they should know about the member; only they see the notes, never the member or other members on the forum | Deleted by its writer or an administrator, or the account is deleted |
| Drafts: what they typed into a reply, a new topic (with its title) or a new private message (with whom it is to), and when it was saved | The member, as they type, or with **Save draft** | Filling the form in again; their own list at `/drafts`, which only they see | They post it or delete it, it is left alone for 90 days, its topic or forum is gone, or the account is deleted |
| Bookmarks: the post, a note if they wrote one, and when | The member, with **Bookmark** above a post | Their own list at `/bookmarks`, which only they see | They take it back, or the account is deleted |
| Reactions they left: the post, which reaction, and when | The member, with the buttons under a post | Shown under the post: how many to everyone who may read it, the names to signed-in members | They take it back, a moderator removes it, the post goes (erasing someone's posts removes the reactions to them), or the account is deleted |
| Polls they made: the question, its options, how many choices each member has, when it was made, closes or was closed | The member, when starting a topic (or a moderator, later) | Shown above the topic's posts | Deleted by its author before anyone votes or by a moderator, with the topic, or when their posts are erased |
| Their votes in polls: which options, and when | The member | Counting the votes; changing or withdrawing a vote. Nobody sees who voted for what, only how many | They withdraw it, the poll goes, or with the topic. Deleting the account keeps the votes, counted for the deleted account and no longer linked to the person |
| Private messages they send: the text, to whom (or into which conversation of several), and when; for each conversation, up to which message they have read, whether they removed it from their list, and from which message they read one they were added to | The member, or a member who added them to a conversation of several | Delivering them to the other member, or to the other members of a conversation of several (each from when they joined), who alone read them besides the sender; moderators everywhere and administrators see a message one of the two reports, with up to five before it | Removed once both members removed the conversation (unless a report of it is open). Deleting the account keeps them for the other member, shown as from "deleted account"; erasing their posts also erases the text of their messages |
| Their values of the forum's profile fields | The member, under Settings, or the import | Their profile, and beside their posts for fields shown there; everyone who may see their profile | They change or empty them, an administrator deletes the field or takes the choice away, or the account is deleted |
| Whether they take private messages (from everyone, friends only or nobody), the members they blocked, and the members they call friends | The member, under Settings and on profiles | Refusing messages they do not want; their friends first in who is online, for them alone (nobody else sees their friends) | They change it, unblock, remove a friend, or the account is deleted |
| Reports of private messages they made: the message, the reason, when, and the outcome | The member | The report queue of moderators everywhere and administrators | Deleting the account removes them; otherwise kept with the forum's records |
| Reports they made: the post, the reason, when, and the outcome | The member | The report queue; moderators see who reported | Deleting the account removes them; otherwise kept with the forum's records |
| The moderation log: what moderators and administrators did, to which topic, post or member, and a reason where there is one | The forum | Moderators checking each other's work | Kept with the forum's records; a deleted account in it shows as "deleted account" |
| When an administrator viewed the forum as them, and stopped, on a forum where the server allows it ([Moderation](moderation.md#viewing-the-forum-as-a-member)) | The administrator | The moderation log. While viewing, the administrator sees the pages the member sees, but not their private messages or email address, and cannot change anything | Kept with the forum's records; the view itself ends when the administrator stops or after half an hour |
| Posts of theirs that wait for a moderator ([first posts](moderation.md#first-posts-that-wait-for-a-moderator)): the text, a new topic's title and poll, where and when | The member | Shown to them and to the forum's moderators, who approve or delete them | Approved (then a post like any other) or deleted by a moderator, a spammer's removal, or deleting the account |
| Whether a moderator trusted them or took trust away, for the [new members' limits](moderation.md#new-members) | A moderator | Lifting the limits sooner, or keeping them | Changed by a moderator, or the account is deleted; the moderation log keeps who did it |
| Which forums a member moderates | Administrators | Moderation | Changed by an administrator, or the account is deleted |
| Which notifications they want (messages from the administrators to every member among them), whether by Telegram, email or both, the hour of a daily email digest, and the forums and topics they watch | The member, under Settings and with the Watch buttons; a watch carries over to the new topic when a moderator splits or merges one they watch | Sending [notifications](telegram.md#notifications), and keeping them under the [bell](moderation.md#notifications) | They change it, stop watching, or the account is deleted |
| Each notification: whose post in which topic it is about, whether by Telegram, email or browser push, when it was queued, sent or given up, and why it failed | The member, under Settings; the forum, when someone replies | Sending [notifications](telegram.md#notifications) through the Telegram bot or by [email](email.md) | 30 days after it was sent or given up, or the account is deleted |
| Each browser a member gets push notifications in: the address its push service gave, the browser's public key and secret for encrypting to it, the browser and system as Sessions names them, when it was added and last sent to | The member, with **Notify this browser** under Settings | Sending them [browser push](moderation.md#notifications-in-the-browser) notifications | They remove it, sign out in that browser or end its session under Sessions, the push service says it is gone, or the account is deleted |
| The forum's own key for signing what it sends to push services (a P-256 key pair) | RustBB, the first time a member asks to be notified in a browser | Telling push services the messages are the forum's (RFC 8292) | Kept with the forum |
| Each notification under the bell: what it is about (a post, a private message, a report, a waiting post, or a [message to members](moderation.md#messages-to-every-member)), who it is about, when it came, when the last news joined it, and when the member opened it | The forum, when someone replies, mentions, writes or reports, as the member's switches allow | The member's [notifications](moderation.md#notifications) on the forum | 90 days after its last news, beyond the newest 500, when what it is about is deleted, or the account is deleted |
| Messages administrators sent every member, or a group: the subject, the text, who sent it, to which group, how many it reached, and when | The administrator, under **Admin → Message members** | Showing it to the members it went to, who each have a notification of it | The forum's life; deleting the sender's account leaves it without their name |
| On a forum with a mail server: their email address, once confirmed, with a random token for the unsubscribe link; an address waiting for confirmation, with its link's token, for two days | The member, under Settings | Notifications by [email](email.md), nothing else; nobody else sees it, administrators included | They remove it, unsubscribe, or the account is deleted; an unconfirmed address when its link expires or a new one replaces it |
| Sessions: a random token; the browser and system, such as "Firefox on Linux"; the address (IP) it started from; when it started, was last used (to within five minutes) and expires | The forum, at sign-in; the browser's `User-Agent` header, of which only that summary is kept | Keeping them signed in; showing them where they are signed in, under Settings → Sessions; the address lets administrators ban it along with an abusive account | Sign-out, ending it under Settings → Sessions, expiry (`RUSTBB_SESSION_DAYS`; expired ones are removed at the member's next sign-in), a ban, or deleting the account |
| Invitations they created | The member, if allowed | Registration by invitation | Kept with the forum's records; the creator becomes a deleted account |

RustBB never receives a password. It receives an email address from an OpenID Connect provider, as above, and sends nothing to it; it sends email only to an address the member gives under Settings and confirms, and only notifications, on a forum whose operator set up a mail server ([Email](email.md)). The Telegram login also sends the member's first and last name and a profile photo address: RustBB checks them as part of Telegram's signature and does not store them. OpenID Connect providers and GitHub send a name too, used only to greet the member at registration and not stored. A passkey's private key never leaves the member's device. The address members connect from is kept only with their sessions, as above, and the member sees it on their Sessions page.

### People who ask for an invitation

| Data | Why | Kept until |
| --- | --- | --- |
| Telegram account id, username, first and last name | Showing administrators who is asking; the bot message after approval | They register and delete their account; or an administrator removes it in the database |
| Their note, the answer, and when | Deciding the request | As above |

A declined request is kept so that the same Telegram account cannot ask again.

### Links to sign in by email

When the forum allows [signing in by email](sign-in.md#signing-in-by-email), it keeps, for each link it sent, the address it went to, a hash of the link's token and of the asking browser's cookie, and, when a member was adding it, who: until the link is used, or for 15 minutes. The email itself goes through the forum's mail server, like notifications.

### Members of a forum imported from phpBB or SMF

[`rustbb import phpbb`](importing.md) carries over from phpBB, for each member: the username (in Latin letters, with the original as their display name), the signature, the role, a ban in force with its reason, when they registered and last visited, an uploaded avatar, their topics and posts with their times and edits, attached images and files, their votes in polls, the members they marked as foes (as blocks), whether they took private messages, and only if the operator adds `--messages`, their private messages. It does not read passwords, email addresses, IP addresses or anything else. These are stored as in the table above, and the member gets a copy or deletes them the same way once they have claimed the account.

[`rustbb import smf`](importing.md#moving-from-smf) carries over the same from SMF: the display name in place of the username, the members they ignored (as blocks) in place of foes, and whether they took private messages from everyone. It reads no passwords, email addresses, IP addresses, birthdates, locations or other profile fields.

| Data | Why | Kept until |
| --- | --- | --- |
| A claim code for an imported account, or a recovery code for an account that lost its way to sign in: which kind, who made it, when, and when it expires | The member taking over or getting back into the account | It is used, replaced by a new one, or the account is deleted; an expired one stays until then, unusable |
| Which phpBB or SMF member number and attachment number became which account and image | Redirecting the old forum's links | Kept with the forum's records |

Posts by the old forum's guests keep the name the guest gave, and belong to an account called `guest`, or with `--name-accounts` to an account for that name, which only an administrator can hand over.

### Banned addresses

Administrators can ban an address or a range of addresses (Admin → Bans, or `rustbb ip ban`). The address, the reason, who banned it and when the ban ends are kept until the ban is lifted or ends. Nobody from a banned address can use the forum.

### Not in the database

- **Cookies:** `rustbb_session`, holding the session token, only after sign-in; `rustbb_oauth`, for the ten minutes of a sign-in through an OpenID Connect provider or GitHub, holding a random value that ties the provider's answer to the browser; `rustbb_telegram`, set for half an hour by the pages that show the Telegram widget, so that a Telegram login is accepted only in a browser that was shown it; and `rustbb_email`, for the 15 minutes a link to sign in by email works, so that it works only in the browser that asked. All are needed for signing in, so they need no consent banner. There are no analytics or third-party cookies.
- **Telegram:** the login button on the sign-in page is loaded from `telegram.org`, so Telegram sees visitors of that page. The forum's bot sends messages through `api.telegram.org`: notifications (the title of the member's topic, the name of who replied and a link) and invitation requests and approvals. Telegram therefore sees them.
- **Push services:** a member who presses **Notify this browser** gets notifications through the push service of their browser's maker: Google (Firebase Cloud Messaging) for Chrome, Opera, Samsung Internet and the other browsers built on Chromium, Mozilla for Firefox, Apple for Safari, and Microsoft (Windows Push Notification Services) for Edge on Windows. The browser chose that service, and gave the forum the address to send to there. What is sent (the line of news, the forum's name and a link) is encrypted for that browser (RFC 8291), so the service sees only that the forum sent something, when, and how much, and the forum's address, which the forum signs with (RFC 8292). RustBB sends to no other address.
- **Other sign-in providers:** a member who signs in with an OpenID Connect provider or GitHub goes through that provider's pages, so it learns that they use the forum.
- **Images from other sites:** an image from another site in a post or a private message is fetched by the forum, not by the reader's browser, and served from the forum's address ([Images from other sites](moderation.md#images-from-other-sites)), so that site sees only the server's address, once for each image, and learns nothing of who reads it or where. The images are kept on the server's disk, up to a size the operator sets, the least recently shown going first.
- **Update check:** only if the operator sets `RUSTBB_UPDATE_CHECK=1`, the server asks GitHub once a day for the newest release's version. Nothing about members or the forum is sent; GitHub sees the server's address. See [Learning of new releases](upgrading.md#learning-of-new-releases).
- **Memory:** to limit how often someone can sign in, register or post, the server keeps visitors' IP addresses and member ids in memory, with the times of their attempts in the last hour at most, and the addresses links to sign in by email went to, for a day at most. While someone registers, the account they signed in with waits in memory for up to thirty minutes. While a page is kept up to date ([live updates](deployment.md#live-updates)), the server holds the visitor's address (an IPv6 address by its /64), to limit how many pages one visitor keeps open, and forgets it when the page closes. For who is online, the server counts visitors in memory by a hash of their address that only the running process can make, and forgets each after 15 minutes. For how often a topic is read, it keeps such a hash of the member's id, or of the visitor's network, with the topic for an hour, so that each counts once an hour; only the counts are written, never who read what. None of this is written to disk, and it is gone at a restart.
- **Logs:** each request's method and path, never its query string; and events such as a new registration (account id, username, role and the provider), a sign-in method added, or an invitation request (Telegram id). Where the logs go and how long they are kept is the operator's choice: [Monitoring](monitoring.md#logs).
- **Metrics,** when enabled, contain counts only, nothing about a person: [Monitoring](monitoring.md#metrics).

## A copy of one's data

Signed-in members download everything above about themselves under **Settings → Your data**, as a JSON file: their account, groups, avatar, and attached images and files, the accounts and passkeys they sign in with, sessions, notifications (those sent and those under the bell), the browsers they get push notifications in (without their addresses or keys), watched forums and topics, reactions they left, polls they made and their votes, the private messages they sent (those sent to them belong to the other member and are not in it), the members they blocked, their bookmarks and drafts, warnings they were given (without who gave them), moderators' notes about them (without who wrote them), reports they made, what they have read, topics, posts (including ones a moderator deleted, and whether they or a moderator deleted each), the invitations they created and their invitation request.

For someone who cannot sign in, such as a banned member, the operator makes the same file on the server:

```sh
rustbb user export alice > alice.json
```

## Deleting an account

Members delete their own account under **Settings → Delete account**, by typing their username again. On the server:

```sh
rustbb user delete alice                 # posts stay, by "deleted account"
rustbb user delete alice --erase-posts   # their posts' text is erased too
```

Deleting an account at once:

- ends all its sessions;
- removes every account and passkey it signed in with, its avatar, its notifications (under the bell too), the browsers it got push notifications in, watched forums and topics, reactions, reports, forum moderation and reading marks, the "About me" text, the display name, the signature, the chosen language and the sign-in times, and replaces the username with `deleted-<number>`, shown as "deleted account";
- removes their invitation request and any invitation meant for them;
- removes their blocks, and others' blocks of them, and their reports of private messages;
- keeps their private messages for the other member, shown as from "deleted account", who can no longer write back;
- keeps their votes in polls, so that the counts stay right: they are counted for the deleted account, which nothing links to the person any more;
- frees the username, and lets the same Telegram or other account register again as a new member.

Their posts stay, shown as by a deleted account, so that discussions still make sense. With **Also erase all my posts** (or `--erase-posts`), the text, images and files of every post they wrote are erased, with the reactions to them, the polls they made (and the votes in those) and the text of their private messages, and topics in which nobody else wrote are removed. The titles of topics they started that others replied to stay; a moderator can remove those.

The only administrator cannot delete their account: another member must be made administrator first.

Posts in forums that visitors may read are also in the forum's feeds and sitemap, which feed readers and search engines fetch. A deleted post or account leaves them at once, but copies already fetched are outside the forum's control.

RustBB overwrites deleted data in the database file (SQLite's `secure_delete`). Copies made before the deletion still have it: the [backups](deployment.md#backups), and the automatic copy taken before each upgrade. The forum's own daily backups (`RUSTBB_BACKUP_PATH`), and their encrypted copies at the operator's storage provider if any, let it go with the last copy that has it, after five weeks at most; other copies go when the operator deletes those files.
