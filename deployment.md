# Deployment

RustBB is one executable. It listens on a local port, keeps everything in one SQLite file, and leaves HTTPS to a web server in front of it. [Getting started](getting-started.md) walks through the whole setup; this page has the details.

## What it needs

One CPU and 1 GB of memory is plenty. Every change to RustBB is checked against a budget on a forum of 1,000 members, 2,000 topics, 50,000 posts, 125,000 reactions, 200 polls and 10,000 private messages: at a steady 100 requests a second, with the server on one CPU, 95% of pages are answered within 50 ms, and the server uses under 50 MB of memory. It typically uses under half of both. Processing an uploaded image takes more for a moment, up to a few hundred megabytes for a large photo; RustBB processes one at a time. The database of such a forum is about 32 MB, a quarter of it the search index; allow room for backups beside it. Searches are held to the same budget, even for a word in every post.

## systemd

Every Linux archive has a unit, [`deploy/rustbb.service`](https://github.com/rustbb/releases/blob/main/deploy/rustbb.service):

```sh
sudo install -m 755 rustbb /usr/local/bin/rustbb
sudo mkdir -p /etc/rustbb
sudo install -m 600 env.example /etc/rustbb/env    # then edit it
sudo cp deploy/rustbb.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now rustbb
```

The service runs as a dynamic user with no login and no home, under `ProtectSystem=strict`. It listens on `127.0.0.1:8080` and keeps the database in `/var/lib/rustbb/rustbb.db`, which systemd creates and owns for it. Migrations run on every start. Logs go to the journal: `journalctl -u rustbb`; [Monitoring](monitoring.md) has JSON logs and metrics.

To run the [command line](command-line.md#on-a-server-with-systemd) on such a server, run it as the service does, so the database files keep their owner.

## Packages

Each of these sets up the same service, with the same unit and settings file; Homebrew, last, is for trying RustBB out:

- **The install script** downloads the archive for the machine and `SHA256SUMS` from the release, refuses an archive that does not match, checks the signature of `SHA256SUMS` too when [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) is installed, and installs as the steps above do. Read it before running it:

  ```sh
  curl -fsSLO https://rustbb.github.io/install.sh
  sudo sh install.sh                  # --version 0.5.0 for another release; --help for the rest
  ```

  It does not start the forum on a new install. Run again, it upgrades: the settings stay, and a running forum restarts. Without root, or on macOS, it installs only the binary, into `~/.local/bin` or `--dir`.
- **Debian and Ubuntu** (amd64, arm64): the package `rustbb`, from the APT repository at `https://rustbb.github.io/apt`, so upgrades come with `apt upgrade`:

  ```sh
  sudo install -d -m 0755 /etc/apt/keyrings
  sudo curl -fsSLo /etc/apt/keyrings/rustbb.gpg https://rustbb.github.io/apt/rustbb.gpg
  printf 'Types: deb\nURIs: https://rustbb.github.io/apt\nSuites: stable\nComponents: main\nSigned-By: /etc/apt/keyrings/rustbb.gpg\n' |
    sudo tee /etc/apt/sources.list.d/rustbb.sources
  sudo apt update && sudo apt install rustbb
  ```

  The package suggests `xenia-server`, Xenia's package, as the web server in front: with [Xenia's APT repository](https://xenia-platform.github.io/apt/) added too, `sudo apt install rustbb xenia-server` sets up both. Without the repository, each release has the package as a file, covered by its signed `SHA256SUMS`: `sudo apt install ./rustbb_0.10.1_amd64.deb` (or `_arm64`). Installed that way, it upgrades from the repository once that is added.
- **Fedora and EL9/EL10** (Rocky Linux, AlmaLinux, RHEL; x86_64, aarch64): the package `rustbb`, from the dnf repository at `https://rustbb.github.io/rpm`, so upgrades come with `dnf upgrade`:

  ```sh
  sudo curl -fsSLo /etc/yum.repos.d/rustbb.repo https://rustbb.github.io/rpm/rustbb.repo
  sudo dnf install rustbb
  ```

  dnf checks the signature of each package and of the repository's metadata. Without the repository, each release has the package as a file, covered by `SHA256SUMS`: `sudo dnf install ./rustbb-0.10.1-1.x86_64.rpm` (or `.aarch64`). Those files are not signed themselves; the repository's copies are.
- **Homebrew** (macOS, and Linux), for trying RustBB out on your own computer: `brew install rustbb/tap/rustbb`, then `brew services start rustbb` runs a forum on `http://127.0.0.1:8080/`. Its settings are in `$(brew --prefix)/etc/rustbb/.env`, its database in `$(brew --prefix)/var/lib/rustbb`; restart it after changing them with `brew services restart rustbb`, and upgrade with `brew upgrade rustbb`. A forum on the internet runs on a Linux server, as above.

Both repositories are signed by RustBB's OpenPGP key, `8A5C 916C 2231 973F 4D69 F84D 675A 145E BCF4 5CC2`: `gpg --show-keys /etc/apt/keyrings/rustbb.gpg` shows it, and dnf shows it before importing it. They keep the last three releases, so `apt install rustbb=VERSION` or `dnf downgrade rustbb` can go back one or two, though not past a release that migrated the database ([Going back](upgrading.md#going-back)).

The packages install the binary as `/usr/bin/rustbb` (the install script and the archive use `/usr/local/bin/rustbb`; with a package, write `/usr/bin/rustbb` in [the command line's alias](command-line.md#on-a-server-with-systemd)), the unit as `/usr/lib/systemd/system/rustbb.service` and the settings as `/etc/rustbb/env`, readable by root only. They do not start the forum either: a new forum takes its name and registration mode from the settings when it first starts, so set it up first, check it, then:

```sh
sudo systemctl enable --now rustbb
```

An upgrade keeps edited settings and restarts a running forum, which backs up the database before migrating it ([Upgrading](upgrading.md)). Removing the package leaves the forum's data in `/var/lib/rustbb`; purging a Debian package removes `/etc/rustbb` too, never the data.

## FreeBSD

FreeBSD 14 and 15, amd64 and arm64: the package `rustbb` comes from RustBB's [pkg repository](https://rustbb.github.io/pkg/), signed by RustBB's RSA key. As root, to add the repository and install it:

```sh
mkdir -p /usr/local/etc/pkg/keys /usr/local/etc/pkg/repos
fetch -o /usr/local/etc/pkg/keys/rustbb.pub https://rustbb.github.io/pkg/rustbb.pub
sha256 /usr/local/etc/pkg/keys/rustbb.pub
printf 'rustbb: {\n  url: "https://rustbb.github.io/pkg/${ABI}",\n  signature_type: "pubkey",\n  pubkey: "/usr/local/etc/pkg/keys/rustbb.pub",\n  enabled: yes\n}\n' \
  > /usr/local/etc/pkg/repos/rustbb.conf
pkg update -r rustbb && pkg install -y -r rustbb rustbb
```

`sha256` should print `ff1acecac4db6aa020212bb93e3b540fe52b4a12bd6cb5ead18854375004b567`; if it prints anything else, remove the key and stop. The repository has the newest release only. Each release also has the package as a file, covered by its signed `SHA256SUMS`, for a server without the repository or for going back to it:

```sh
fetch https://github.com/rustbb/releases/releases/download/v0.10.1/rustbb-0.10.1-freebsd-amd64.pkg
pkg add ./rustbb-0.10.1-freebsd-amd64.pkg    # or -arm64
```

The package installs the binary as `/usr/local/bin/rustbb`, the rc.d script as `/usr/local/etc/rc.d/rustbb` and the settings as `/usr/local/etc/rustbb/env`, readable by root only, which the script reads before it starts the forum. The forum runs as the user `rustbb`, which the package adds, under daemon(8), which starts it again if it stops. Unless the settings say otherwise, it listens on `127.0.0.1:8080` and keeps the database in `/var/db/rustbb/rustbb.db`; its log is `/var/log/rustbb/rustbb.log`, which newsyslog rotates daily. Like the Linux packages, it does not start the forum: set it up first, then:

```sh
sysrc rustbb_enable=YES
service rustbb start
```

To upgrade, `pkg upgrade` (or `pkg add` the new release's package). A running forum goes on as it was, since pkg does not let a package start services; `service rustbb restart` then runs the new version, which backs up the database before migrating it ([Upgrading](upgrading.md)). Edited settings stay. `pkg delete rustbb` stops the forum and leaves its data in `/var/db/rustbb`, and its settings if they were edited. To run the [command line](command-line.md#on-freebsd), run it as `rustbb`.

The same archive without the package, `rustbb-0.10.1-freebsd-x86_64.tar.gz` (or `-arm64`), has the binary and the rc.d script as `deploy/rustbb`. For the web server in front, Xenia has a FreeBSD package too, `xenia-server`, from its [pkg repository](https://xenia-platform.github.io/pkg/).

## A web server in front

RustBB speaks plain HTTP on `127.0.0.1`. A web server in front takes the visitors, holds the HTTPS certificate and passes requests on. Behind any of them, set `RUSTBB_TRUST_PROXY=1` and the `https://` address in `RUSTBB_BASE_URL`.

Serve the forum on the standard HTTPS port, 443, if members sign in with Telegram: its login widget appears on no other port ([Telegram](telegram.md#port-443-only)). A forum on another port, such as `:8443`, needs [another way to sign in](sign-in.md).

### Xenia

[Xenia](https://xenia-platform.github.io) is the recommended one: it gets and renews Let's Encrypt certificates by itself, redirects plain HTTP to HTTPS, and replaces `X-Forwarded-For` with the visitor's address, so nobody can fake theirs. [`deploy/xenia.conf.js`](https://github.com/rustbb/releases/blob/main/deploy/xenia.conf.js) is a complete config for Xenia 0.17 or newer. Install Xenia from its APT repository on Debian or Ubuntu:

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/xenia.gpg https://xenia-platform.github.io/apt/xenia.gpg
printf 'Types: deb\nURIs: https://xenia-platform.github.io/apt\nSuites: stable\nComponents: main\nSigned-By: /etc/apt/keyrings/xenia.gpg\n' |
  sudo tee /etc/apt/sources.list.d/xenia.sources
sudo apt update && sudo apt install xenia-server
```

Replace the domain and the email address in the config, then:

```sh
sudo install -o root -g xenia -m 640 deploy/xenia.conf.js /etc/xenia/xenia.conf.js
sudo xenia check /etc/xenia/xenia.conf.js && sudo systemctl reload xenia
```

Point the domain's DNS at the server first: Let's Encrypt checks it. Xenia's [documentation](https://xenia-platform.github.io) covers FreeBSD, Homebrew and Docker as well.

### Caddy and Nginx

[`deploy/Caddyfile`](https://github.com/rustbb/releases/blob/main/deploy/Caddyfile) does the same with Caddy, which also gets certificates by itself. [`deploy/nginx.conf`](https://github.com/rustbb/releases/blob/main/deploy/nginx.conf) is a server block for Nginx on port 80; add HTTPS with your usual certificate tool. It sets `X-Forwarded-For` to the address Nginx saw, never to what the client sent.

### Live updates

Each open page with JavaScript keeps one connection to `/live`, a stream of server-sent events: a topic's last page hears of new replies, and a member's pages of the header's counts. RustBB sends something every 25 seconds and marks the stream `X-Accel-Buffering: no` and `Cache-Control: no-transform`, so Xenia, Caddy and Nginx pass it on as it comes, without buffering or compressing it. A web server that ends a quiet response sooner than that, or buffers it whatever it says, only stops pages updating: they work as before, and show the news when they are loaded again.

`RUSTBB_LIVE_MAX_CONNECTIONS` (1,000 unless set) is how many pages RustBB keeps up to date at once, and one visitor, by address (an IPv6 address by its /64), holds at most 20. Past either, pages simply do not update. Each costs little memory and no database work until something happens; `rustbb_live_connections` in the [metrics](monitoring.md#metrics) shows how many are open. `0` turns live updates off.

## Feeds and search engines

Feed readers and search engines see what visitors see, whoever asks: forums for members or staff have no feeds and are left out of the sitemap.

| Address | |
| --- | --- |
| `/feed.atom`, `/feed.rss` | The newest 20 topics in the forum, each with its first post |
| `/f/{id}/feed.atom`, `/f/{id}/feed.rss` | The same for one forum |
| `/t/{id}/feed.atom`, `/t/{id}/feed.rss` | The newest 20 posts in a topic |
| `/sitemap.xml` | The front page, the forums and every topic, 10,000 topics to a file |
| `/robots.txt` | Keeps crawlers away from search, sign-in, settings and administration, and names the sitemap |

Pages link to their feeds, so browsers and feed readers find them from the address of the forum, a forum or a topic. Each page also names its canonical address, the one with the topic's or forum's current name in it, and carries OpenGraph tags, so a link pasted into a chat shows the topic's title, the start of its first post and its first image. All of these use `RUSTBB_BASE_URL`; check that it is the address visitors use.

Feeds can be cached for five minutes and answer `304 Not Modified` to a reader that already has the latest one. To keep a forum out of search engines and feeds, make it readable by signed-in members only (see [Who may read and post](moderation.md#who-may-read-and-post)).

## Backups

The forum is the database file and the uploads directory beside it (avatars and images in posts; `RUSTBB_UPLOADS_PATH`). Set `RUSTBB_BACKUP_PATH` to a directory, and the running forum backs both up there every day:

```sh
RUSTBB_BACKUP_PATH=/mnt/backup/rustbb
```

- A consistent copy of the database, named after when it was made (`rustbb-20261115T031500Z.db`), written under another name first so a copy that did not finish never counts. The first comes a minute after the forum starts, then one a day.
- The uploads, in `uploads/` beside the copies: each file once, since an upload never changes.
- It keeps the newest copy of each of the last seven days that have one, and of each of the four weeks before them, and removes older copies and the uploads none of the kept copies has.

A failed backup is logged, shown on the Admin page, and tried again an hour later. **Admin** shows the newest backup and anything wrong with them; so does `rustbb check`, which also warns when there are none, when the newest is more than two days old, or when the directory is on the database's own disk. The metric `rustbb_backup_time_seconds` is for alerts ([Monitoring](monitoring.md)).

A backup on the same disk survives mistakes, not the disk or the server: choose another disk, a mounted network share, or copy the directory elsewhere, with `rsync` or any file backup.

Copies hold members' sessions and email addresses: the forum writes them, and their directory, readable by its own account only. Keep it so wherever you copy them.

The systemd unit lets the forum write only to `/var/lib/rustbb`. `RUSTBB_BACKUP_PATH=/var/lib/rustbb/backups` works as it is, with another disk mounted there or the directory copied elsewhere. A directory outside needs `sudo systemctl edit rustbb`, adding

```ini
[Service]
ReadWritePaths=/mnt/backup/rustbb
```

and must be writable by the service. In Docker, mount a second volume and point `RUSTBB_BACKUP_PATH` at it.

Without `RUSTBB_BACKUP_PATH`, `rustbb backup PATH` writes a consistent copy of the database while the forum runs; run it from cron or a systemd timer, as the service user (see [Command line](command-line.md#on-a-server-with-systemd)), and copy the uploads directory after it. [Litestream](https://litestream.io) can stream the database to object storage continuously instead.

### Off-site copies

A backup on the server goes down with the server. With S3-compatible object storage, the forum also sends each copy and upload there, encrypted on the way with [age](https://age-encryption.org) to a public key, so neither the storage nor anyone who takes the server can read them: only the secret key you keep elsewhere can.

1. Make a key pair, on your own computer if you can:

   ```sh
   rustbb backup-key
   ```

   Keep the secret key (`AGE-SECRET-KEY-1…`) in a password manager or on paper, never on the server: without it no copy can be read, and with it anyone can read them all. `age-keygen` makes a pair that works the same.

2. Make a bucket and a key for it with your provider, then add to the settings, beside `RUSTBB_BACKUP_PATH`:

   ```sh
   RUSTBB_BACKUP_RECIPIENT=age1…               # the public key
   RUSTBB_BACKUP_S3_ENDPOINT=https://s3.eu-central-003.backblazeb2.com
   RUSTBB_BACKUP_S3_BUCKET=forum-backups
   RUSTBB_BACKUP_S3_REGION=eu-central-003
   RUSTBB_BACKUP_S3_ACCESS_KEY=…
   RUSTBB_BACKUP_S3_SECRET_KEY=…
   ```

   The endpoint is the provider's S3 address, without the bucket: `https://s3.REGION.amazonaws.com` for AWS, `https://s3.REGION.backblazeb2.com` for Backblaze B2, `https://ACCOUNT.r2.cloudflarestorage.com` for Cloudflare R2 (region `auto`), `https://REGION.your-objectstorage.com` for Hetzner. SeaweedFS (`weed server -s3`) works for one of your own; on the same machine it may be `http://127.0.0.1:8333`, anything else must be `https://`. The key needs to list, read, write and delete in the bucket.

3. Run `rustbb check`, which asks the bucket whether the key works, and restart the forum.

After each backup, and a minute after the forum starts, it sends the copies the bucket lacks, as `rustbb-<time>.db.age`, and the new uploads, as `uploads/<name>.age`. The bucket keeps copies by the same rule as the directory: the last seven days and four weeks. Admin shows when the copies last went and why a try failed; a failed try is tried again an hour later. `rustbb_backup_offsite_time_seconds` is for alerts.

Any copy opens with the age tool too, without RustBB: `age -d -i key.txt rustbb-20261115T031500Z.db.age > rustbb.db`.

Encryption keeps the copies secret, not genuine: whoever takes the server has the public key and the bucket's key, and could add a copy of their own or delete the real ones. Turn on versioning for the bucket (Object Lock where the provider has it), so that copies deleted or replaced can still be fetched, and look at the name of the copy `rustbb restore` says it took before you start the forum again.

### Restoring

Stop the forum, then:

```sh
rustbb restore                  # the newest copy in RUSTBB_BACKUP_PATH
rustbb restore /mnt/backup/rustbb/rustbb-20261115T031500Z.db
rustbb restore --bucket --identity key.txt     # the newest copy in the bucket
```

On a new server, install RustBB, put the old settings back (the off-site ones included), save the secret key in a file only you can read, and run `rustbb restore --bucket --identity key.txt`: it fetches the newest copy, decrypts it, puts it in place, and brings back the uploads. Then delete the key file, and start the forum. `--bucket` with a copy's name restores that one instead, and `--identity` also decrypts a `.age` copy you downloaded yourself.

It refuses while the forum runs (a serving forum holds a lock, `rustbb.db.lock` beside the database), and refuses a copy that is damaged, is not a RustBB database, or comes from a newer RustBB. The database it replaces is kept next to it as `rustbb-before-restore-<time>.db`, and uploads the forum lacks come back from the backup's `uploads/`. Start the forum again: a copy from an older version is migrated as at any upgrade. Run it as the service user, with the forum's settings, as other commands.

A new version backs the database up by itself before it migrates it: see [Upgrading](upgrading.md#the-automatic-backup). That copy sits next to the database, on the same disk, so it does not replace your own backups.

## Without a web server

For a test on a local network, RustBB can listen on all addresses itself: `RUSTBB_BIND=0.0.0.0:8080` and `RUSTBB_BASE_URL=http://<address>:8080`, with `RUSTBB_TRUST_PROXY=0`. Telegram login needs the domain set with BotFather, so a public forum needs its domain and HTTPS.
