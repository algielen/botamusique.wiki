#### There are multiple way to manage the bot as automatic service.

You can use a `Systemd` service with this file:
```
[Unit]
Description=XANA

[Service]
ExecStart=/home/azlux/botamusique/venv/bin/python /home/azlux/botamusique/mumbleBot.py -s mumble.*******.net -u XANA -c Bots
Restart=always
Type=simple
RestartSec=15s
WorkingDirectory=/home/az/botamusique

[Install]
WantedBy=multi-user.target
```

----

You can use the programm `Supervisor`, here an example of the config you can use : 
```
[program:bot]
command=/home/azlux/botamusique/venv/bin/python /home/azlux/botamusique/bot.py -s **** -u *****-c Channel
autostart=true
autorestart=true
startretries=10
startsecs=10
stopwaitsecs=5
user=azlux
```