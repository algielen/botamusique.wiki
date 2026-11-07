The application supports a URL prefix through `X-Script-Name`, the external scheme
through `X-Scheme`, and the client address through `X-Real-IP`.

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
enabled = True
is_web_proxified = True
listening_addr = 127.0.0.1
listening_port = 8181
access_address = https://music.example.com/xana
```

Keep the backend reachable only by your trusted proxy. For a proxy in another
container, use a private shared network and the bot's container address instead of
loopback. Configure [authentication](Web-interface-auth-methods) for users.
