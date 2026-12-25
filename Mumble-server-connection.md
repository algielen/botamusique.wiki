## Mumble server connection and TLS

The bot always connects to the Murmur server over TLS 1.2 or newer. By default
(`tls_verify = off` in the `[server]` section of `configuration.ini`) the
server certificate is **not** verified — the connection is encrypted but not
authenticated, and the bot logs a loud warning at startup. This is the historic
behavior and is vulnerable to man-in-the-middle attacks; enable verification
on untrusted networks.

```ini
[server]
host = mumble.example.com
port = 64738
tls_verify = on
```

### Options

| Option | Values | Meaning |
| --- | --- | --- |
| `tls_verify` | `off` (default), `on`, `pin` | Certificate verification mode. `off` warns at startup. |
| `tls_ca_bundle` | path to a PEM CA bundle | Extra certificates to trust, e.g. your self-signed Murmur certificate or a private CA. Combined with the system trust store when `tls_verify = on`. |
| `tls_server_name` | hostname | Overrides the name the certificate is checked against (SNI/hostname), e.g. when `host` is an IP address whose certificate carries only a DNS name. |
| `tls_pinned_fingerprint` | SHA-256 hex of the server certificate (DER), colons optional | With `tls_verify = pin`, the connection fails unless the peer certificate's SHA-256 matches. Suitable for self-signed servers without a CA bundle. |

### Examples

Public CA certificate (default system trust store):

```ini
[server]
tls_verify = on
```

Self-signed server certificate trusted via bundle:

```ini
[server]
tls_verify = on
tls_ca_bundle = murmur-cert.pem
```

Self-signed server by fingerprint pin (get it with
`openssl s_client -connect host:64738 </dev/null 2>/dev/null | openssl x509 -outform DER | sha256sum`):

```ini
[server]
tls_verify = pin
tls_pinned_fingerprint = 9f:86:d0:81:...:c5
```

Connecting by IP with a DNS-named certificate:

```ini
[server]
host = 192.0.2.10
tls_verify = on
tls_server_name = mumble.example.com
```

Client-certificate authentication continues to work through the existing
`certificate` option (`-C` / `BAM_CERTIFICATE`); it is independent of server
verification. If verification fails, the bot logs the TLS error and does not
connect (fail closed).

## Administrator identities (8.14.0)

Administrative commands and web-account ownership use registered Mumble user IDs,
not display names. Configure administrators in `configuration.ini` as:

```ini
[bot]
admin = id:1;id:2;
```

`cert:<certificate_hash>` is accepted for certificate-based identities, and
`config:<name>` can explicitly identify a web-config identity. Legacy display-name
entries are **not** credentials and fail closed: a registered user claiming an old
name must not inherit administrator privileges. Only an already-established
explicit `admin_identity` mapping is honored, and it remains authoritative across
renames. Back up the settings database before upgrading and review every legacy
entry.

After upgrading, start the bot once with the existing configuration. Send `!me`
or `!id` (no administrator rights required) to receive your own stable key
privately, together with your display name, registration/user ID, certificate
hash, account type, and effective admin status. Then replace each bare name with
the corresponding `id:`/`cert:` entry and restart. The command accepts no target
user, so it cannot be used to enumerate other users' identities.

This administrator compatibility rule is separate from web-account migration:
`!web` and `!password` also refuse to transfer a bare legacy web account merely
because a registered user currently has the same display name. See
[Web interface auth methods](Web-interface-auth-methods) for the upgrade caveat.
