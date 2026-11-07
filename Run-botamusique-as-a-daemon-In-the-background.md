**There are multiple ways to run the bot as an automatic service.**

You can create a systemd service with this file:
```
[Unit]
Description=XANA

[Service]
ExecStart=/home/algielen/botamusique/.venv/bin/botamusique --config /home/algielen/botamusique/configuration.ini -s azlux.fr -u XANA -c Bots
Restart=always
Type=simple
RestartSec=15s
WorkingDirectory=/home/algielen/botamusique

[Install]
WantedBy=multi-user.target
```

----

You can use the [Supervisor](http://supervisord.org/). Here's an example of the configuration file: 
```
[program:bot]
command=/path/to/botamusique/.venv/bin/botamusique --config /path/to/botamusique/configuration.ini
autostart=true
autorestart=true
startretries=10
startsecs=10
stopwaitsecs=5
user={user name}
environment=HOME='/home/{user name}'
```