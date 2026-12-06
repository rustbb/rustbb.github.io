# Sign-in

RustBB keeps no passwords. Members sign in with an account they already have, or with a passkey:

- **[Telegram](telegram.md)**, through the forum's bot.
- **OpenID Connect**: Google, Keycloak, Authentik, or any other provider that offers it.
- **GitHub**.
- **Passkeys**, added to an account under **Settings → Sign-in**, or alone, when the forum allows [signing up with a passkey](#signing-up-with-a-passkey).
- **Email**: a link sent to the member's address, when the forum [sends email](email.md) and allows [signing in by email](#signing-in-by-email).

Set up as many as you like; the login page shows each one. A member's first sign-in registers them, as [the registration mode](telegram.md#registration) allows, and they choose a forum username. Afterwards they can add more ways to sign in to the same account under **Settings → Sign-in**, and remove any but the last one. An account belongs to one forum member: the same Google or Telegram account cannot sign in to two.

`rustbb check` lists the redirect address to register with each provider, and asks each OpenID Connect provider whether it answers. As with [Telegram](telegram.md#the-bot), RustBB reaches providers over IPv6 and IPv4 side by side, so a broken route of one kind does not stop sign-in.

## OpenID Connect

Register the forum as a client (an "application") with the provider: a confidential client with a client secret, for the authorization code flow, with the redirect URI `https://forum.example.com/auth/oauth/NAME/callback`. NAME is a name of your choosing, in letters and digits, which also goes into the settings:

```sh
RUSTBB_OIDC_NAME_ISSUER=https://id.example.com
RUSTBB_OIDC_NAME_CLIENT_ID=...
RUSTBB_OIDC_NAME_CLIENT_SECRET=...
RUSTBB_OIDC_NAME_LABEL=Example ID     # optional: the button says "Sign in with Example ID"
```

Without a label, the button uses NAME with a capital letter. RustBB finds the provider's addresses in its discovery document (`ISSUER/.well-known/openid-configuration`) and asks for the scopes `openid profile email`. It suggests a forum username from the account's `preferred_username` or email, and shows the email to the member, so they can tell their accounts apart.

Members are recognized by the issuer and the account's `sub`, so NAME and the label can change later without anyone losing their sign-in. Changing the issuer address makes every account from that provider a stranger.

### Google

In the [Google Cloud console](https://console.cloud.google.com/apis/credentials), create an OAuth client ID of the type "Web application", with the redirect URI above (Google allows `http://` only for `localhost`). Set up the OAuth consent screen first if asked.

```sh
RUSTBB_OIDC_GOOGLE_ISSUER=https://accounts.google.com
RUSTBB_OIDC_GOOGLE_CLIENT_ID=1234-abc.apps.googleusercontent.com
RUSTBB_OIDC_GOOGLE_CLIENT_SECRET=...
```

### Keycloak

In the realm, create a client: OpenID Connect, "Client authentication" on, "Standard flow" on, with the redirect URI above as a valid redirect URI. The secret is on the client's Credentials tab. The issuer is the realm's address:

```sh
RUSTBB_OIDC_KEYCLOAK_ISSUER=https://sso.example.com/realms/community
RUSTBB_OIDC_KEYCLOAK_CLIENT_ID=forum
RUSTBB_OIDC_KEYCLOAK_CLIENT_SECRET=...
RUSTBB_OIDC_KEYCLOAK_LABEL=Community account
```

### Authentik

Create an OAuth2/OpenID provider (a confidential client, with the redirect URI above) and an application that uses it. The issuer is shown on the provider's page, and ends in the application's slug:

```sh
RUSTBB_OIDC_AUTHENTIK_ISSUER=https://auth.example.com/application/o/forum
RUSTBB_OIDC_AUTHENTIK_CLIENT_ID=...
RUSTBB_OIDC_AUTHENTIK_CLIENT_SECRET=...
```

## GitHub

GitHub's sign-in is OAuth 2 rather than OpenID Connect, so it has settings of its own. Create an OAuth app under **Settings → Developer settings → OAuth Apps** on GitHub, with the forum's address as the homepage and `https://forum.example.com/auth/oauth/github/callback` as the authorization callback URL. Generate a client secret there:

```sh
RUSTBB_GITHUB_CLIENT_ID=Ov23li...
RUSTBB_GITHUB_CLIENT_SECRET=...
```

RustBB asks GitHub for no scopes: it reads only the account's public id, login and name.

## Passkeys

Passkeys need nothing in the settings, but browsers allow them only on `https://` addresses (and on `localhost`), and the forum must have a domain name rather than an IP address. A passkey belongs to the domain in `RUSTBB_BASE_URL`: moving the forum to another domain leaves members' passkeys behind, so they need another way to sign in then.

A member adds a passkey under **Settings → Sign-in** after signing in another way. The device, a password manager or a security key keeps it; signing in then takes what the device asks for: its screen lock, fingerprint or face, or for a security key without a PIN, a touch.

### Signing up with a passkey

With **Allow sign-up with a passkey alone** on under **Admin → Settings** (it is off by default), the login page offers newcomers **New here? Sign up with a passkey**. They choose a username, type an invitation code if the [registration mode](telegram.md#registration) asks for one, and their device makes a passkey for the new account: no Telegram, GitHub or other account behind it. In `INVITE` mode only codes anyone may use work here, since invitations for a Telegram username are for that account; requests for an invitation are for Telegram accounts, too. `CLOSED` closes this way in as well.

Such sign-ups have no other account behind them, so they are easier to script than the others: at most three an hour come from one network (per address for IPv4, per /64 for IPv6), as for every way of registering. Keep an eye on new members while it is on, or use `INVITE` mode with it.

### Recovery codes

A member whose only way to sign in is a passkey loses the account with the device or password manager that held it, so **Settings → Sign-in** asks members with a single way to add a second. If they lose it anyway, an administrator makes a **recovery code** under **Admin → Users** (the **Recovery code** button), or on the server with [`rustbb user recover <username>`](command-line.md). Make sure first that it is them asking: whoever has the code can add a way to sign in to the account.

The code works once, for 7 days, and a new one replaces it; the moderation log records that it was made, and by whom. The member opens **Have a code from an administrator?** on the login page, enters it, and their device makes a new passkey for the account; or they sign in with Telegram, an OpenID Connect provider or GitHub and enter it on the registration page, and that account then signs in to theirs. They can then remove the lost passkey under **Settings → Sign-in**. Recovery codes work whatever the registration mode and whether or not signing up with a passkey is allowed. [Claim codes](importing.md#4-members-claim-their-accounts) for imported accounts are entered the same two ways.

## Signing in by email

With **Anyone may sign in, or join, by a link sent to their email address** on under **Admin → Settings** (off by default; or `rustbb settings set email-signin on`), and the forum sending [email](email.md), the login page takes an email address and sends a link to it. The link signs in once, within 15 minutes, in the browser that asked for it; opened in another browser, or after that, it does nothing. The page says the same whether or not the address has an account, so it does not tell anyone who is a member.

An address nobody signs in with yet joins: the link opens the registration page, as for the other ways in, with the forum's rules and an invitation code if the [registration mode](telegram.md#registration) asks for one, and the address then gets the member's notifications by email. A member adds email as a way in under **Settings → Sign-in** with such a link, followed in the same browser while signed in, and removes it there like the others; the address then also gets their notifications. An address a member gets notifications at, but does not sign in with, does not join a second time: its owner is told to add it instead.

At most ten links an hour go out for one network, three an hour and ten a day to one address, and a hundred an hour from the whole forum. Imported members come without their addresses, so they [claim their accounts](importing.md#4-members-claim-their-accounts) first, then add email.

## The first administrator

`RUSTBB_ADMIN_TELEGRAM_ID` names the Telegram account that can always register and becomes administrator ([Telegram](telegram.md#the-first-administrator)), on a forum served on port 443. On a forum without Telegram, create an invitation on the server with `rustbb invite create`, register with it, and run `rustbb user role <name> admin`.

Choose at least one way to sign in that works where the forum runs: Telegram needs [port 443](telegram.md#port-443-only), while GitHub, OpenID Connect and passkeys work on any `https://` address. [`rustbb check`](command-line.md#checking-the-setup) fails loudly, and the server logs it at every start, when no way to sign in can work and the forum has no administrator yet.

## Nobody can sign in

If the login page offers no button that works, and so nobody can become administrator:

1. Run `rustbb check`: it says which way of signing in cannot work, and why.
2. Make one work: serve the forum on port 443 for Telegram, or add [GitHub](#github) or [OpenID Connect](#openid-connect) to the environment and restart the forum, or, on an `https://` address with a domain name, allow [signing up with a passkey](#signing-up-with-a-passkey) with `rustbb settings set passkey-signup on`, or, with a [mail server](email.md), [signing in by email](#signing-in-by-email) with `rustbb settings set email-signin on`.
3. If registration is closed, open it with `rustbb settings set registration INVITE` (`RUSTBB_REGISTRATION` only sets a new forum's first mode), and create a code with `rustbb invite create`.
4. Register on the login page, then make yourself administrator on the server with `rustbb user role <name> admin`. Close registration again under **Admin → Settings** if you like.

A running forum applies `rustbb settings set` within a minute; there is no need to restart it.

## How sign-in is checked

- **OpenID Connect and GitHub** use the authorization code flow with PKCE. The `state` sent to the provider is also kept in a cookie, so the answer is accepted only in the browser that asked, once, within ten minutes. The code is exchanged at the provider's token endpoint with the client secret. The ID token comes from that exchange, directly from the provider over HTTPS, so its signature is not checked separately; its issuer, audience, expiry and nonce are. The provider's addresses must be `https://`.
- **Passkeys** are checked with [ring](https://github.com/briansmith/ring): the signature over the authenticator's data and the challenge, the forum's origin and domain, and a use count that only goes up, which reveals a copied key. RustBB stores each passkey's public key, never anything secret.
- **Signing up with a passkey** checks the username and the invitation code before the device makes the passkey, and again, with the registration mode and the setting, when it comes back; the account and its passkey are made together, or not at all. A code from an administrator is likewise looked at first and used up only when the new passkey is stored. Tries at codes share a limit of five an hour per network with the registration page's code form.
- **Email links** carry a random token of 32 bytes; the forum keeps only its SHA-256, and that of a cookie the asking browser got, and both must match, once, within 15 minutes. The link opens a page with a button, as mail programs open links on their own to check them.
- **Adding a method** with its button under **Settings → Sign-in** joins the account at once. An account that arrives any other way while someone is signed in, by a link to a provider or a Telegram login, is added only after they confirm, because any site can send a browser there.
- Logs never record query strings, so the codes and login payloads in callback addresses stay out of log files.
