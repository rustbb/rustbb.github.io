# Email

RustBB can send members' notifications by email as well as through the [Telegram bot](telegram.md#notifications): replies to their topics, mentions, replies in topics they watch, new topics in forums they watch, private messages, and reports and posts that wait for moderators. Members without Telegram get them only this way. Email is for notifications only: it is never a way to sign in, and the forum sends nothing else.

It is off unless you give RustBB a mail server to send through. Without one, RustBB stores no email addresses and sends no email.

## Setting it up

RustBB hands each email to your mail server over SMTP; the server does the delivering. Use your mail provider's SMTP submission service, or a transactional email service, with a sender address on a domain whose SPF and DKIM records allow that server, so the emails are not taken for spam.

```sh
RUSTBB_SMTP_HOST=smtp.example.com
RUSTBB_SMTP_FROM=forum@example.com
RUSTBB_SMTP_USER=forum@example.com
RUSTBB_SMTP_PASSWORD=...
```

| Variable | Default | Meaning |
| --- | --- | --- |
| `RUSTBB_SMTP_HOST` | | The mail server; email is off without it |
| `RUSTBB_SMTP_PORT` | `587`, or `465` with `tls`, or `25` with `none` | Its port |
| `RUSTBB_SMTP_SECURITY` | `starttls`, or `tls` on port 465 | `starttls`: plain at first, then TLS before anything else is said; `tls`: TLS from the start; `none`: no TLS, only for a mail server on the same machine (`localhost`, `127.0.0.1` or `::1`) |
| `RUSTBB_SMTP_USER`, `RUSTBB_SMTP_PASSWORD` | | The account to sign in with (AUTH PLAIN or LOGIN); leave both out for a server that needs none |
| `RUSTBB_SMTP_FROM` | | The address emails come from; the forum's name goes with it |

The server's certificate is checked against the same Mozilla roots the Telegram bot's connection uses, built into the binary, so the Docker image needs no certificate files. Then [`rustbb check`](command-line.md#checking-the-setup) connects, starts TLS and signs in, without sending anything.

## What members do

Under **Settings → Notifications → Email**, a member types an address (one they signed in with through an OpenID Connect provider is offered), and RustBB emails a link to it. Nothing else is sent there until they follow the link, within two days; the page it opens asks them to press **Confirm**, since mail programs open links on their own to check them. They can remove the address there at any time.

Members with Telegram as well choose **Send them by: Telegram, Email or Both**; Telegram stays the default. Members without Telegram get email. The kinds of notification they ticked apply to both ways, and replies that come before an email is sent join it, as with the bot.

Every notification email has a link that stops all email from the forum and removes the address, and says so in its headers (`List-Unsubscribe` with one-click `List-Unsubscribe-Post`, RFC 8058), so mail programs can show an unsubscribe button. A mail server that refuses an address outright (a 5xx answer) gets no more tries for that email; other failures are tried again, as bot messages are, up to five times.

If you remove the mail server later, notifications go to members' Telegram again where they have it, and emails still queued are given up.

## A daily digest

Once they have an address, members choose under **Settings → Notifications** between one email for each notification, the default, and **one email a day** at an hour they pick. Times are in UTC, as everywhere on the forum. The digest lists replies to their topics, mentions, replies in topics they watch, new topics in forums they watch, and private messages, each with its link; news of one topic or conversation is one line ("3 new replies…"), as in a single email. It covers what came before that hour since the last digest, and nothing is sent on a day with nothing new. What no longer needs telling by then is left out: a private message they have read, a topic they stopped watching, a deleted post. A digest lists at most 100 pieces of news and says how many more there are, with a link to New posts.

Telegram messages are not held for it: a member who gets both has the bot's messages at once and their email once a day. Moderators' messages about reports and posts that wait for them, and warnings, always come at once. A digest that fails to go is tried again as other emails are. Going back to one email each sends what was waiting at once.

## Privacy

The address is kept with the member's account, shown to nobody else (administrators included), included in their data export, and removed when they remove it, unsubscribe or delete the account. See [Privacy](privacy.md).
