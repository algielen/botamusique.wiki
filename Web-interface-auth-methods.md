The web interface is disabled by default. Enable it with `[webinterface] enabled = True`.
Set `access_address` to the URL users should open. Use HTTPS when exposing it through
a reverse proxy, and choose a private `flask_secret` value.

## Token (default)

```ini
[webinterface]
auth_method = token
web_access_requires_registration = True
token_ttl = 604800
```

Send `!web` privately to obtain an access address and a separate token. The
requester must have a registered account on the Mumble server. The legacy
`web_access_requires_registration` option is retained for configuration
compatibility, but setting it to `False` does not allow guest token or password
accounts. Account records are keyed by the registered Mumble user ID rather than
by a mutable display name.

**Upgrade caveat (8.14.0):** a bare legacy account row is never transferred
just because a registered Mumble user currently has the same display name.
`!web` and `!password` fail closed in that case, leaving the old row, tokens, and
privileges untouched. Back up both databases and explicitly migrate legacy rows
during a maintenance window. The web password flow may opt in to migration only
after verifying the existing credential; a name match alone is never sufficient.
New registered users with no conflicting legacy row receive stable accounts
normally.

The token page submits the token via a POST form. API clients can use an
`Authorization: Bearer <token>` header. Query-string tokens (`?token=...`) are
rejected, and new access addresses never contain credentials. This keeps tokens
out of browser history, referrers, and request URLs. Only token hashes are stored
in the settings database.

Tokens expire after `token_ttl` seconds (seven days by default). Requesting a new
token revokes the user's previous token and browser sessions based on it; changing
a password also revokes tokens. Keep the private Mumble message containing the
token confidential.

For browser-authenticated state-changing requests (POST/PUT/PATCH/DELETE), the
bot requires a valid same-origin `Origin` or `Referer`, comparing scheme, host,
and effective port. Null, missing, malformed, and cross-origin values are
rejected before authentication, so a rejected login cannot create a session.
A cookie-less Bearer API client is exempt. Browser sessions are bound to the
current token hash and TTL; cookies use HttpOnly and SameSite=Lax, plus Secure
when `access_address` is HTTPS. Unknown `auth_method` values fail closed (403).

## Password

```ini
[webinterface]
auth_method = password
user = admin
password = choose-a-private-password
```

This configures HTTP Basic authentication. The setting is `user`, not `username`.
Use HTTPS to protect credentials in transit.

An administrator can allow additional Mumble users with `!webuseradd <name>`.
Each registered user sends `!password <password>` privately to the bot, then
signs in with their Mumble display name and password. Password and token account
operations require a registered Mumble identity; guests cannot overwrite an
account by choosing the same display name. Administrators can inspect and remove
access with `!webuserlist` and `!webuserdel <name>`. If an older bare-name row
conflicts, `!password` refuses to migrate it; follow the explicit legacy-row
migration caveat above rather than retrying with another display name.

## None

`auth_method = none` disables authentication. Use it only for an intentionally
trusted, restricted deployment; every client that can reach the interface can
control it. Startup logs warn when authentication is disabled.
