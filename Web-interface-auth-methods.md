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

Send `!web` privately to obtain an access URL. By default the requester must have a
registered account on the Mumble server. Setting `web_access_requires_registration`
to `False` also allows unregistered guests to request tokens.

Tokens expire after `token_ttl` seconds (seven days by default). Requesting a new
URL revokes the user's previous token and browser sessions based on it. Keep access
URLs private. Only token hashes are stored in the settings database.

## Password

```ini
[webinterface]
auth_method = password
user = admin
password = choose-a-private-password
```

This configures HTTP Basic authentication. The setting is `user`, not `username`.
Use HTTPS to protect credentials in transit.

An administrator can allow additional Mumble usernames with `!webuseradd <name>`.
Each user sends `!password <password>` privately to the bot, then signs in with
that Mumble username and password. Administrators can inspect and remove access
with `!webuserlist` and `!webuserdel <name>`.

## None

`auth_method = none` disables authentication. Use it only for an intentionally
trusted, restricted deployment; every client that can reach the interface can
control it. Startup logs warn when authentication is disabled.
