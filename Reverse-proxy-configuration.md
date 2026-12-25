The application supports a URL prefix through `X-Script-Name`, the external scheme
through `X-Scheme`, and the client address through `X-Real-IP`. These headers are only
honored when the direct peer is in `trusted_proxies` (comma-separated CIDRs, default
`127.0.0.0/8, ::1` — i.e. a proxy on the same host). If your reverse proxy runs on
another host, add its address, otherwise the headers are ignored so a directly
exposed instance cannot be spoofed. When headers are ignored, the bot logs a
warning once per peer address naming it and pointing at `trusted_proxies`, so an
upgrade that changes proxy behavior is visible in the log.

Example nginx location inside an existing HTTPS server block:

```nginx
location /xana {
    proxy_pass http://127.0.0.1:8181;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Scheme $scheme;
    proxy_set_header X-Script-Name /xana;
}
```

Configure the bot:

```ini
[webinterface]
# trusted_proxies = 127.0.0.0/8, ::1   # add the proxy host when remote
enabled = True
is_web_proxified = True
listening_addr = 127.0.0.1
listening_port = 8181
access_address = https://music.example.com/xana
```

Keep the backend reachable only by your trusted proxy. For a proxy in another
container, use a private shared network and the bot's container address instead of
loopback. Configure [authentication](Web-interface-auth-methods) for users.

Set `access_address` to the external HTTPS URL so session cookies are marked
Secure. Browser state-changing requests must have an Origin/Referer whose scheme,
host, and effective port match that external address; preserve the Host and
X-Scheme headers shown above.
