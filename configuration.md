# Configuration

RustBB is configured with environment variables. With systemd they come from `/etc/rustbb/env` (the unit's `EnvironmentFile`); with Docker, from `--env-file` or `environment:`. A `.env` file in the working directory is read too, for variables not already set. `env.example` in every archive lists them all.

An empty value counts as unset. Settings are read when the server starts: restart it after a change. [`rustbb check`](command-line.md#checking-the-setup) checks them without starting the server.

| Variable | Default | Meaning |
| --- | --- | --- |
| `RUSTBB_BASE_URL` | `http://` and the listen address | The forum's public address, such as `https://forum.example.com`. Used for links, feeds, the sitemap and link previews, the session cookie (`Secure` when it is `https://`) and the Telegram login. |
| `RUSTBB_SITE_NAME` | `RustBB` | The site name a new forum starts with; then see [Site settings](#site-settings) |
| `RUSTBB_REGISTRATION` | `INVITE` | `OPEN`, `INVITE` or `CLOSED` for a new forum; then see [Site settings](#site-settings) |
| `RUSTBB_TELEGRAM_BOT_TOKEN` | | The bot's token from BotFather |
| `RUSTBB_TELEGRAM_BOT_USERNAME` | | The bot's username, without `@` |
| `RUSTBB_ADMIN_TELEGRAM_ID` | | The numeric Telegram id that can always register and becomes administrator |
| `RUSTBB_OIDC_<NAME>_ISSUER`, `_CLIENT_ID`, `_CLIENT_SECRET`, `_LABEL` | | Sign-in with an OpenID Connect provider such as Google, Keycloak or Authentik; see [Sign-in](sign-in.md#openid-connect) |
| `RUSTBB_GITHUB_CLIENT_ID`, `RUSTBB_GITHUB_CLIENT_SECRET` | | Sign-in with GitHub; see [Sign-in](sign-in.md#github) |
| `RUSTBB_SMTP_HOST`, `RUSTBB_SMTP_PORT`, `RUSTBB_SMTP_SECURITY`, `RUSTBB_SMTP_USER`, `RUSTBB_SMTP_PASSWORD`, `RUSTBB_SMTP_FROM` | | A mail server for notifications by email; off without `RUSTBB_SMTP_HOST`. See [Email](email.md#setting-it-up) |
| `RUSTBB_TRUST_PROXY` | `0` | `1` behind a web server such as Xenia, Caddy or Nginx: the last `X-Forwarded-For` entry is then the visitor's address, for rate limits. Leave it `0` when visitors reach RustBB directly, or they could fake their address. |
| `RUSTBB_SESSION_DAYS` | `30` | How long a sign-in lasts |
| `RUSTBB_SHOW_VERSION` | `1` | `0` hides the version in the "Powered by RustBB" footer |
| `RUSTBB_CUSTOM_CSS` | | A stylesheet of your own, such as `/etc/rustbb/custom.css`, added after RustBB's; see [Look](#look) |
| `RUSTBB_LOG` | `info` | Log filter, such as `info` or `info,tower_http=debug` |
| `RUSTBB_LOG_FORMAT` | `text` | `json` writes one JSON object per line, for log collectors; see [Monitoring](monitoring.md#logs) |
| `RUSTBB_METRICS_BIND` | | Address and port for Prometheus metrics, such as `127.0.0.1:9090`; off when unset. See [Monitoring](monitoring.md#metrics) |
| `RUSTBB_BIND` | `127.0.0.1:8080` | Address and port to listen on |
| `RUSTBB_DATABASE_PATH` | `rustbb.db` | The SQLite database; created if missing |
| `RUSTBB_UPLOADS_PATH` | `uploads` next to the database | Where avatars and files attached to posts are stored; created at the first upload. Back it up with the database ([Deployment](deployment.md#backups)) |
| `RUSTBB_BACKUP_RECIPIENT` | none | The public key (`age1…`) off-site copies are encrypted to; make a pair with `rustbb backup-key` and keep the secret key away from the server ([Deployment](deployment.md#off-site-copies)). Needed with `RUSTBB_BACKUP_S3_*` |
| `RUSTBB_BACKUP_S3_ENDPOINT` | none | The S3-compatible storage's address, without the bucket, such as `https://s3.eu-central-003.backblazeb2.com`; `https://` but for a server on this machine. With the bucket, it turns off-site copies on |
| `RUSTBB_BACKUP_S3_BUCKET` | none | The bucket off-site copies go to |
| `RUSTBB_BACKUP_S3_REGION` | `us-east-1` | The bucket's region, as the provider names it (`auto` for Cloudflare R2) |
| `RUSTBB_BACKUP_S3_ACCESS_KEY` | none | The key that lists, reads, writes and deletes in the bucket |
| `RUSTBB_BACKUP_S3_SECRET_KEY` | none | Its secret |
| `RUSTBB_BACKUP_S3_PREFIX` | none | A folder in the bucket for the copies, such as `rustbb`, to share a bucket |
| `RUSTBB_BACKUP_PATH` | none | A directory where the running forum backs itself up every day: a copy of the database and the uploads, the last seven days and four weeks kept. Best on another disk. Without it, no backups of its own ([Deployment](deployment.md#backups)) |
| `RUSTBB_UPLOAD_MAX_MB` | `5` | The largest image or other file a member may upload, in megabytes; `0` turns avatars and attachments off |
| `RUSTBB_REMOTE_IMAGES_MB` | `500` | How much the [images from other sites](moderation.md#images-from-other-sites) the forum fetched may take on disk, in megabytes, in `remote/` in `RUSTBB_UPLOADS_PATH`; the least recently shown go first. `0` turns fetching them off |
| `RUSTBB_LIVE_MAX_CONNECTIONS` | `1000` | Open pages that RustBB keeps up to date at once, such as a topic's new replies; `0` turns live updates off. See [Live updates](deployment.md#live-updates) |
| `RUSTBB_UPDATE_CHECK` | `0` | `1` asks GitHub once a day whether a newer release is out, and says so on the Admin page; off unless set. See [Learning of new releases](upgrading.md#learning-of-new-releases) |

The systemd unit sets `RUSTBB_BIND` and `RUSTBB_DATABASE_PATH` itself (`127.0.0.1:8080` and `/var/lib/rustbb/rustbb.db`), and so does the image (`0.0.0.0:8080`, same database). Leave them out of the environment file: a value there overrides theirs.

`env.example` ends with `RUSTBB_DEV_LOGIN`, which only development builds read; release builds ignore it.

## Site settings

The site name, a short description, the language, the registration mode, whether a passkey alone may sign up ([Sign-in](sign-in.md#signing-up-with-a-passkey)), whether one may sign in by email ([Sign-in](sign-in.md#signing-in-by-email)), the forum's rules, and the forum's colours and logo are set under **Admin → Settings**, and take effect at once. On the server, [`rustbb settings get` and `rustbb settings set`](command-line.md) read and change the name, language, registration mode and sign-up with a passkey; a running forum applies them within a minute. They are kept in the database, with the forum's content.

`RUSTBB_SITE_NAME` and `RUSTBB_REGISTRATION` only give the first values: the first start of a new forum, or of a forum upgraded from 0.3, stores them. After that the database's values count, and the variables are ignored; [`rustbb check`](command-line.md#checking-the-setup) warns when they still differ, so they can be removed.

The description is shown on the front page and to search engines (the pages' meta description).

### The forum's rules

Administrators write the forum's rules, in Markdown and up to 20,000 characters, under **Admin → Settings → The forum's rules**. They are shown at `/rules`, with the date their text last changed, and every page's footer links to them. Whoever joins while there are rules, with a passkey or through Telegram, GitHub or an OpenID Connect provider, is shown them and must tick **I have read the rules and accept them** first; when they did is kept with their account and is in [their data export](privacy.md#a-copy-of-ones-data). Members who joined before there were rules, or before they changed, are not asked again, and neither are owners claiming an imported account. With no rules, there is no page, no link and nothing to accept.

Each forum can have rules of its own, under **Admin → Categories & forums**, in its row's **Add rules**: they are shown above its topics and on its **New topic** page. [Moving from phpBB](importing.md) brings each forum's rules.

### Languages

RustBB speaks English and Russian. The forum's language, under **Admin → Settings**, is what visitors see, and what the feeds, the moderation log's details and the bot's messages use for members who have not chosen one. Each member can choose their own under **Settings**, for the pages and the bot's messages to them. The command line, the logs and `rustbb check` stay in English: they are for whoever runs the forum.

Everything a page says comes from `locales/en.toml` and `locales/ru.toml`, built into the binary. Another language is one more such file with the same keys, its plural rules in `src/i18n.rs` and a line in its list of languages; `cargo test` checks that every language has every key and the same placeholders. What members write, and the names of devices in their session list ("Firefox on Linux"), are not translated.

### Members and who is online

`/members`, linked in the header, lists the members: by name, newest first, or by number of posts, and finds them by part of their name. Banned and deleted accounts are not on it, and neither is the guest account that imported posts by guests belong to. Below the forums, the front page shows **Who is online**: the members who opened a page in the last 15 minutes, and how many visitors did (people reading without signing in; programs that say they are crawlers, feeds and files are not counted). A member who turns off **Show me in who is online** under **Settings** is left out of it, though still on the member list. Each member sees their [friends](moderation.md#friends) first in it.

Members see both. Visitors see them only if **Visitors see the member list and who is online** is on under **Admin → Settings**; it is off by default, and visitors who open `/members` are then asked to sign in.

The front page ends with the forum's **Statistics**: how many posts and topics there are (deleted ones aside) and how many members the member list counts, for everyone; and, where the front page shows who is online, the newest member. There too, **Birthdays today** names the members whose birthday it is, by the date in UTC (29 February's on 28 February in other years), with how old they turn when they gave the year. A member gives a birthday under **Settings → Profile**, with or without the year; it shows on their profile and on the front page only if they tick **Show my birthday**, is in their data export, and goes with the account. [Moving from phpBB or SMF](importing.md) brings members' birthdays, shown as they were there.

### Look

Under **Admin → Settings**:

- **Accent colour:** links, buttons, panel headings and quotes, written as `#rrggbb` (or `#rgb`). It must have a contrast of at least 4.5:1 with the light page background, as WCAG AA asks of text; RustBB refuses a lighter one and says by how much it falls short. The pale tint behind panel headings and the lighter shade used in dark mode are made from it, keeping the same contrast.
- **Header colour:** the bar at the top of every page. Any colour works: its text turns white or black, whichever reads better.
- **Logo:** an image shown in the header in place of the site name, 40 pixels high, on the header colour; the site name stays its text for screen readers. PNG, JPEG, GIF or WebP, decoded and encoded again like members' images, and stored with them in `RUSTBB_UPLOADS_PATH` (at most 120 pixels high). A transparent PNG works best. Uploading needs uploads on (`RUSTBB_UPLOAD_MAX_MB` above 0).
- **App icon:** the forum's icon on phones' Home Screens, on the installed forum and on its browser tab ([the forum as an app](#the-forum-as-an-app)). A square image, at least 512 pixels across; anything else is cut to a square from its middle, kept as a 512-pixel PNG and made smaller as needed. Until one is uploaded, the icon is a white speech bubble on the header colour, which follows that colour. **Back to the speech bubble** removes an uploaded one.

Empty colour fields keep RustBB's own. For anything else, `RUSTBB_CUSTOM_CSS` names a stylesheet that comes after RustBB's and the colours above, so it can change them too. RustBB's colours are CSS variables at the top of its stylesheet, `/static/style.css` on any forum (`--accent`, `--head`, `--panel` and so on), and redefining them is the simplest way to restyle the forum; mind the dark scheme (`@media (prefers-color-scheme: dark)`) and the contrast. The file is read when the forum starts, so restart it after a change; one that is missing, larger than 512 KB or not UTF-8 text stops the start, and `rustbb check` says so. The pages' Content-Security-Policy lets the stylesheet load images and fonts only from the forum itself or as `data:` URLs.

There are no template overrides: the pages' HTML is RustBB's, so that upgrades never break a forum's look.

### The forum as an app

Every forum has a web app manifest, `/manifest.webmanifest`, with its name, description, language, header colour and icon. Browsers that install sites (Chrome, Edge and others on computers and Android) offer to install the forum, and phones can add it to their Home Screen; it then opens at the front page in a window of its own, without the browser's address bar, and pages tint the browser's bar in the header colour. On an iPhone or iPad, a forum added to the Home Screen and opened from there can take [browser push](moderation.md#notifications-in-the-browser), which Safari gives no site in a tab; **Notify this browser** says so in Safari there. There are no offline pages: the forum needs its connection as before. Nothing needs setting up, but the app icon above.
