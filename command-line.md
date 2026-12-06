# Command line

The `rustbb` binary is the server and its administration tool. Without a command it runs the server.

```text
rustbb serve                         # the default
rustbb check                         # check the settings, database and bot; change nothing
rustbb migrate                       # back up, apply pending migrations and exit
rustbb migrate --dry-run             # show what migrate would do; change nothing
rustbb user list
rustbb user role <name> admin        # user | moderator | admin
rustbb user ban <name>               # also ends their sessions
rustbb user ban <name> --reason "Spam" --days 7   # 0 days, the default, is for good
rustbb user unban <name>
rustbb user timeout <name> 3 --reason "Cool off"   # no posting for 3 days; 0 days ends it
rustbb user export <name>            # everything stored about them, as JSON
rustbb user delete <name>            # delete the account; --erase-posts erases their posts too
rustbb user claim <name>             # a code to claim an account imported from phpBB
rustbb user recover <name>           # a code to add a sign-in method to an account that lost its own
rustbb ip list                       # banned addresses
rustbb ip ban 203.0.113.0/24 --reason "Spam" --days 30
rustbb ip unban 203.0.113.0/24
rustbb group create Volunteers --description "Helpers" --shown
rustbb group add Volunteers alice bob   # also remove; list, members, delete
rustbb settings get                  # the site settings
rustbb settings set registration INVITE   # also name, language, passkey-signup on|off, email-signin on|off, impersonation on|off
rustbb invite create                 # one registration, no expiry
rustbb invite create --uses 5 --days 7
rustbb invite create --for alice     # for one Telegram account; no code to type
rustbb invite list
rustbb request list                  # people who asked for an invitation
rustbb request approve <id>          # invites them; the bot tells them
rustbb request decline <id>
rustbb backup /path/to/copy.db       # a consistent copy while the forum runs, as it is
rustbb restore                       # the newest backup in RUSTBB_BACKUP_PATH, on a stopped forum
rustbb restore --bucket --identity key.txt   # the newest off-site copy
rustbb backup-key                    # a key pair for off-site copies
rustbb import phpbb phpbb.sql --files /var/www/phpbb   # a phpBB forum, into a new one
rustbb import smf smf.sql --files /var/www/smf         # an SMF forum, into a new one
rustbb licenses                      # licenses of the components in the binary
rustbb --version                     # version, commit and build date
rustbb help <command>
```

The commands read the same [settings](configuration.md) as the server and open the same database, so give them the same environment. `request approve` sends a Telegram message, so it needs the bot settings as well. `user export` and `user delete` are for requests under data protection law: see [Privacy](privacy.md). A running server applies `ip ban` and `ip unban` within a minute; account bans apply at once.

Like the server, every command that opens the database, except `backup` and `migrate --dry-run`, first applies any pending migrations, with the [automatic backup](upgrading.md#the-automatic-backup) before them. `backup` copies the database as it is.

## Commands and options

Every command and option, which stay as they are across 1.x ([Stability](stability.md)). `rustbb --version` and `rustbb help` work everywhere; `--help` after any command explains it.

| Command | Options | What it does |
| --- | --- | --- |
| `rustbb serve` | | Applies pending migrations and runs the server; the default |
| `rustbb check` | `--offline` | Checks the settings, the database and the bot; changes nothing |
| `rustbb migrate` | `--dry-run` | Backs up the database, applies pending migrations and exits |
| `rustbb backup <path>` | | Writes a consistent copy of the database, as it is |
| `rustbb backup-key` | | Makes a key pair for off-site copies: prints the secret key, to keep away from the server, and the public key for `RUSTBB_BACKUP_RECIPIENT` ([Deployment](deployment.md#off-site-copies)) |
| `rustbb restore <path>` | `--bucket`, `--identity` | Puts a backup in place of the database, on a stopped forum: PATH, a copy or a directory of them, or without it the newest copy in `RUSTBB_BACKUP_PATH`. Checks the copy first, keeps the database it replaces next to it as `rustbb-before-restore-<time>.db`, and copies back uploads the forum lacks. `--bucket` restores the newest off-site copy (or the one PATH names) and its uploads; `--identity` names the file with the secret key that decrypts it, or a copy ending in `.age` given as PATH ([Deployment](deployment.md#restoring)) |
| `rustbb user list` | | Lists the members |
| `rustbb user role <username> <role>` | | Makes a member a `user`, `moderator` or `admin` |
| `rustbb user ban <username>` | `--reason`, `--days` | Bans a member and ends their sessions; 0 days, the default, is for good |
| `rustbb user unban <username>` | | Lifts a member's ban |
| `rustbb user timeout <username> <days>` | `--reason` | Times a member out from posting for 1 to 30 days: they still sign in and read ([Moderation](moderation.md#time-out-from-posting)); 0 days ends a time out early. Not for moderators or administrators |
| `rustbb user purge <username>` | `--ban-addresses` | Removes a spammer: bans them for good and erases every topic, post, poll, reaction and private message of theirs, as **Remove as spammer** does ([Moderation](moderation.md#removing-a-spammer)); with `--ban-addresses`, also bans the addresses they signed in from for 30 days. Not for moderators or administrators |
| `rustbb user export <username>` | | Prints everything stored about a member, as JSON |
| `rustbb user delete <username>` | `--erase-posts` | Deletes an account; `--erase-posts` erases its posts too |
| `rustbb user claim <username>` | | Makes a code with which the owner of an [imported](importing.md) account claims it |
| `rustbb user recover <username>` | | Makes a recovery code with which a member who lost their way to sign in, such as their only passkey, adds a new one ([Sign-in](sign-in.md#recovery-codes)) |
| `rustbb ip list` | | Lists banned addresses |
| `rustbb ip ban <address>` | `--reason`, `--days` | Bans an address or a range, such as `203.0.113.0/24` |
| `rustbb ip unban <address>` | | Lifts the ban on an address or range |
| `rustbb group list` | | Lists [groups](moderation.md#groups), with how many members each has and the forums it opens |
| `rustbb group create <name>` | `--description`, `--shown` | Makes a group; `--shown` shows it on its members' profiles to everyone |
| `rustbb group delete <name>` | | Deletes a group; its forums stay, for staff and their other groups |
| `rustbb group members <name>` | | Lists a group's members |
| `rustbb group add <name> <usernames>` | | Puts members in a group; a running forum lets them in at once |
| `rustbb group remove <name> <usernames>` | | Takes members out of a group; a running forum shuts them out at once |
| `rustbb settings get` | | Prints the site settings of **Admin → Settings** |
| `rustbb settings set <key> <value>` | | Changes one: `registration` (`OPEN`, `INVITE` or `CLOSED`), `name`, `language` (`en` or `ru`), `passkey-signup` (`on` or `off`), `email-signin` (`on` or `off`: [signing in by email](sign-in.md#signing-in-by-email)), or `impersonation` (`on` or `off`: administrators may [view the forum as a member](moderation.md#viewing-the-forum-as-a-member), which only this command switches on). A running forum applies it within a minute. For a forum nobody can sign in to yet ([Sign-in](sign-in.md#nobody-can-sign-in)), or a setup by script |
| `rustbb invite create` | `--uses`, `--days`, `--for` | Creates an invitation code, or an invitation for one Telegram account |
| `rustbb invite list` | | Lists invitation codes |
| `rustbb request list` | | Lists requests for an invitation |
| `rustbb request approve <id>` | | Invites the person who asked; the bot tells them |
| `rustbb request decline <id>` | | Declines a request |
| `rustbb import phpbb <dump>` | `--prefix`, `--files`, `--messages`, `--name-accounts`, `--dry-run` | Imports a phpBB forum into a new one: [Moving from phpBB](importing.md) |
| `rustbb import smf <dump>` | `--prefix`, `--files`, `--messages`, `--name-accounts`, `--charset`, `--dry-run` | Imports an SMF forum into a new one: [Moving from SMF](importing.md#moving-from-smf) |
| `rustbb licenses` | | Prints the licenses of the components in the binary |

Every command exits with status 0 when it succeeds and 1 when it fails.

## Checking the setup

`rustbb check` reads the settings like the server, then reports one line per check: `ok`, `warn` or `FAIL`, each with what to do about it.

```text
RustBB 0.3.0 (befd76d058 2026-10-29)
warn  base URL      RUSTBB_BASE_URL=http://forum.example.com is not https: sign-in cookies are sent unencrypted. ...
ok    telegram      bot @example_forum_bot
ok    proxy         listening on 127.0.0.1:8080; visitors' addresses come from the web server
ok    registration  INVITE: registration needs an invitation (set under Admin, Settings); Telegram id 123456789 can always register and becomes administrator
ok    database      /var/lib/rustbb/rustbb.db: up to date, 1.2 MB
FAIL  telegram API  Telegram rejects the token: copy it again from @BotFather (/mybots, API Token)
1 problem to fix, 1 warning
```

It checks the public address, the bot's token and username, the proxy setting against the listen address, the registration mode and first administrator, the custom stylesheet, and the database: whether it opens, and whether migrations are pending or come from a newer version. It asks Telegram whether the token works and belongs to the named bot, and, if the [update check](upgrading.md#learning-of-new-releases) is on, asks GitHub for the newest release once (`warn` when it is newer, or cannot be reached); `--offline` skips both. It creates and migrates nothing, and exits with status 1 if anything fails. Run it after changing the settings, and with a new binary before upgrading.

## On a server with systemd

The service runs as a dynamic user that owns the database. Run commands the same way, not as root, so the database files keep their owner:

```sh
sudo systemd-run --pipe --wait --quiet -p DynamicUser=yes -p StateDirectory=rustbb \
    -p EnvironmentFile=/etc/rustbb/env -E RUSTBB_DATABASE_PATH=/var/lib/rustbb/rustbb.db \
    /usr/local/bin/rustbb user list
```

A shell alias saves typing:

```sh
alias rustbb='sudo systemd-run --pipe --wait --quiet -p DynamicUser=yes -p StateDirectory=rustbb -p EnvironmentFile=/etc/rustbb/env -E RUSTBB_DATABASE_PATH=/var/lib/rustbb/rustbb.db /usr/local/bin/rustbb'
```

A backup written this way lands where the service user may write, such as `/var/lib/rustbb/`.

## On FreeBSD

The [package](deployment.md#freebsd)'s service runs as the user `rustbb`, with the settings in `/usr/local/etc/rustbb/env`, which only root reads. As root, run commands the same way, so the database files keep their owner; a shell function saves typing:

```sh
rustbb() {
    sh -c 'set -a; . /usr/local/etc/rustbb/env; : "${RUSTBB_DATABASE_PATH:=/var/db/rustbb/rustbb.db}"
        exec chroot -u rustbb -g rustbb / /usr/local/bin/rustbb "$@"' rustbb "$@"
}
rustbb user list
```

A backup written this way lands where `rustbb` may write, such as `/var/db/rustbb/`.

## In Docker

```sh
docker exec rustbb rustbb user list
```

See [Docker](docker.md#the-command-line).
