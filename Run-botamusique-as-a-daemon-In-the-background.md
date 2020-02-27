**There are multiple ways to run the bot as an automatic service.**

You can create a systemd service with this file:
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

You can use the [Supervisor](http://supervisord.org/). Here's an example of the configuration file: 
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