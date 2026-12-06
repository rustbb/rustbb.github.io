# Telegram

Members can sign in with the [Telegram Login Widget](https://core.telegram.org/widgets/login). RustBB keeps no passwords and asks Telegram for no email address: the forum knows a member's Telegram id, and the forum username they chose at registration, independent of the Telegram username. Telegram is one of the ways to sign in; [Sign-in](sign-in.md) has the others.

## The bot

The login widget belongs to a bot. Create one with [@BotFather](https://t.me/BotFather) (`/newbot`), then send BotFather `/setdomain` with the forum's bare domain, such as `forum.example.com`: no `https://`, no port, no path. The widget works only there. Set:

```sh
RUSTBB_TELEGRAM_BOT_TOKEN=123456:ABC...
RUSTBB_TELEGRAM_BOT_USERNAME=example_forum_bot    # without the @
RUSTBB_BASE_URL=https://forum.example.com
```

The bot also sends [notifications](#notifications) and messages about invitation requests (below). For that the server must reach `api.telegram.org` over HTTPS, and a bot can only write to people who allowed it at login; the login widget asks them.

### Port 443 only

Telegram shows its login widget only on the bot's domain, and a domain cannot carry a port: it tells browsers that only `https://forum.example.com` may show the widget, which means port 443. A forum on any other port, such as `https://forum.example.com:8443`, gets an empty space where the button should be, and nobody can sign in with Telegram there. Serve the forum on port 443 ([Deployment](deployment.md#a-web-server-in-front)), or, where that is not possible, use another way to sign in: [GitHub, OpenID Connect or sign-up with a passkey](sign-in.md).

[`rustbb check`](command-line.md#checking-the-setup) warns about a port other than 443, and asks Telegram's widget, as a browser would, whether it may appear on the forum's address.

### When the button does not appear

Open the forum's login page with the browser's developer tools (or `rustbb check`):

- **"Bot domain invalid"** in the widget's place: the bot's domain in BotFather is not the forum's. Send `/setdomain` again, choose the bot, and give the bare domain, without `https://` or a port.
- **"oauth.telegram.org refused to connect"**, or an empty space: Telegram accepted the domain, but the page is not on port 443, so the browser may not show the widget. Move the forum to port 443.

RustBB tries Telegram's IPv6 and IPv4 addresses side by side and uses whichever answers first, so a server whose IPv6 route to Telegram is broken still gets through over IPv4. No `/etc/hosts` entry or IPv4 preference is needed (the static Linux binary ignores `/etc/gai.conf` anyway). If [`rustbb check`](command-line.md#checking-the-setup) still cannot reach the Bot API, its warning lists each address it tried and what happened.

## The first administrator

Put your own numeric Telegram id in `RUSTBB_ADMIN_TELEGRAM_ID`. That account can always register, without an invitation and even when registration is closed, and it becomes administrator the first time it signs in. A new forum's first account needs no command line, as long as the forum is on [port 443](#port-443-only): elsewhere the login widget does not appear, and this account cannot sign in either.

Without this setting, create the first invitation on the server with `rustbb invite create`, register with it, and make yourself administrator with `rustbb user role <name> admin` (see [Command line](command-line.md)).

## Registration

The registration mode, set under **Admin → Settings**, decides who can join, whichever way they sign in, including [with a passkey alone](sign-in.md#signing-up-with-a-passkey) when that is allowed (`RUSTBB_REGISTRATION` gives a new forum its first mode; see [Configuration](configuration.md#site-settings)). People who already have an account can always sign in.

| Mode | Who can register |
| --- | --- |
| `OPEN` | Anyone who can sign in |
| `INVITE` (the default) | People with an invitation code, or with an invitation for their Telegram account |
| `CLOSED` | Nobody, except the administrator in `RUSTBB_ADMIN_TELEGRAM_ID` |

## Invitations

In `INVITE` mode, create invitations under **Admin → Invitations** or with `rustbb invite create`. Codes work with every way of signing in; invitations for a username are for Telegram accounts:

- **A code** to pass on, for a number of registrations and a number of days (`--uses 5 --days 7`). Days `0` means it never expires.
- **For a Telegram username** ("For Telegram user", or `--for alice`): when that account registers, the invitation applies by itself and there is no code to type. Nobody else can use its code, and it allows one registration.

## Requests

People who sign in with Telegram and have no code can ask for an invitation on the registration page, with an optional note. (Those who sign in another way need a code: the bot could not tell them about the approval.) The bot messages the administrator about each request, once per Telegram account.

Answer under **Admin → Requests**, or with `rustbb request list`, `rustbb request approve <id>` and `rustbb request decline <id>`. Approving creates an invitation for that Telegram account, and the bot tells them to log in again; there is no code to type. The Requests page says when the bot could not reach them. A declined account cannot ask again.

On the command line, `approve` sends the message itself, so it needs the server's bot settings as well as its database: run it as [Command line](command-line.md#on-a-server-with-systemd) shows.

## Notifications

The bot messages members, with the topic's title and a link to the post (on a forum with a mail server, members can have them [by email](email.md) instead, or as well):

- when someone replies to their topics;
- when someone mentions them, as `@username` in a post (in text, not in code or a link; at most ten people per post);
- when someone replies in a topic they watch;
- when someone starts a topic in a forum they watch, saying in which forum;
- when someone sends them a [private message](moderation.md#private-messages), saying who wrote, with a link to the conversation, but not what the message says;
- for moderators, when someone reports a post in a forum they moderate, and for moderators everywhere and administrators, a private message (see [Moderation](moderation.md#reports));
- for moderators, when a new member's post [waits for them](moderation.md#first-posts-that-wait-for-a-moderator) in a forum they moderate, with a link to the queue but not the post. The report switch covers these too.

The **Watch** button at the top of a topic, or of a forum, starts watching it, and **Settings → Watched** lists the forums and topics a member watches, each with **Stop watching**. Members can also choose to watch every topic they reply to. A forum is watched only while the member may read it: one closed to them later (made staff-only, or they left its group) sends nothing, and is left off the list until it opens again. A topic by someone they [block](moderation.md#private-messages) sends nothing either, and both are checked again when the message goes.

Members turn each kind off under **Settings → Notifications**; all are on at first, and watching the topics one replies to is off. One switch covers watched topics and watched forums. Someone who is several of these at once (mentioned in a new topic in a forum they watch, say) gets one message. Only members who sign in with Telegram get messages, and only from a forum with a bot. Whatever the bot sends, and more, is also under the [bell](moderation.md#notifications) in the header, with or without a bot or a [mail server](email.md), and members can have it [in their browsers](moderation.md#notifications-in-the-browser) too.

Writing a reply only queues the message; a task in the server sends it, a moment later, so nobody waits for Telegram. Replies that come before a member's message is sent join it ("3 new replies to your topic …"), and so do private messages in the same conversation, so a busy topic does not send one message per reply. A private message the member has already read by the time the bot gets to it sends nothing. When Telegram cannot be reached, the server tries again after a minute, five minutes, half an hour and two hours, then gives up. A member who blocked the bot, or never let it write to them, is not tried again; the login widget asks for that permission, and opening the bot in Telegram and pressing **Start** gives it too.

The log says when a message could not be sent, and the [metrics](monitoring.md#metrics) count sent and failed ones. Sent and given-up messages are removed from the database after 30 days.

## How sign-in is checked

Telegram does not offer OpenID Connect. The widget sends a payload signed by Telegram, and RustBB checks it directly: an HMAC-SHA256 keyed with the SHA-256 of the bot token. It rejects payloads older than fifteen minutes and accepts each payload only once, whether it signs in, registers or adds the account. The callback also works only in a browser the forum has just shown the widget to, which the sign-in pages mark with a cookie: a link to a login made elsewhere signs nobody in. The request log never records query strings, so login payloads stay out of log files.
