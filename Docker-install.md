Like standard install, use a reverse-proxy (like nginx) to expose the webinterface. [See this wiki page](https://github.com/azlux/botamusique/wiki/Reverse-proxy-configuration)

Docker Hub have 2 tags:
- `lastest` (default tag) for stable version
- `testing` for last commit version

For 2 bot sharing the same music database, here the docker-compose example:
```
services:
    xana:
        image: azlux/botamusique
        container_name: XANA
        hostname: XANA
        restart: on-failure
        expose:
            - 8181
        environment:
            BAM_CONFIG_file: /config/xana.ini
            BAM_CERTIFICATE: /config/xana.pem
            BAM_MUSIC_DB: /config/music.db
            BAM_DB: /config/setting-xana.db
        volumes:
            - ../data/botamusique/music:/music
            - ../data/botamusique/config:/config
        cpus: 2
    
    glados:
        image: azlux/botamusique
        container_name: GlaDoS
        hostname: GlaDoS
        restart: on-failure
        expose:
            - 8181
        environment:
            BAM_CONFIG_file: /config/glados.ini
            BAM_CERTIFICATE: /config/glados.pem
            BAM_MUSIC_DB: /config/music.db
            BAM_DB: /config/setting-glados.db
        volumes:
            - ../data/botamusique/music:/music
            - ../data/botamusique/config:/config
        cpus: 2    
```