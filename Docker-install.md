## Run with Docker
1. [Docker Hub](#docker-hub)
2. [Build Docker image](#self-building-the-bot)
3. [All environments variables](#environments-variables)

Like all web services, use a reverse-proxy (like nginx) to expose the webinterface. [See this wiki page](https://github.com/algielen/botamusique/wiki/Reverse-proxy-configuration)

### Docker Hub
Docker Hub has these tags:
- `latest` (default tag) for stable version
- `8.5.0` for the release 8.5.0, and so forth

The image runs as UID/GID `568:568`. Make mounted music and configuration directories writable by that account. Configure `[bot] music_folder = /music` and, when using the web interface, `[webinterface] listening_addr = 0.0.0.0` inside the container. Exposing port 8181 also requires a port mapping or a reverse proxy on a shared container network; `expose` alone does not publish it.

For two bots sharing the same music database, this Compose example also shares a settings directory. Folder labels live in each settings database; keep that mapping consistent across bots, and back up both databases and the music files. See [Local music storage](Local-music-storage).
```
services:
    xana:
        image: algielen/botamusique
        container_name: XANA
        hostname: XANA
        restart: on-failure
        expose:
            - 8181
        environment:
            BAM_CONFIG_FILE: /config/xana.ini
            BAM_CERTIFICATE: /config/xana.pem
            BAM_MUSIC_DB: /config/music.db
            BAM_DB: /config/setting-xana.db
        volumes:
            - ../data/botamusique/music:/music
            - ../data/botamusique/config:/config
        cpus: 2
    
    glados:
        image: algielen/botamusique
        container_name: GlaDoS
        hostname: GlaDoS
        restart: on-failure
        expose:
            - 8181
        environment:
            BAM_CONFIG_FILE: /config/glados.ini
            BAM_CERTIFICATE: /config/glados.pem
            BAM_MUSIC_DB: /config/music.db
            BAM_DB: /config/setting-glados.db
        volumes:
            - ../data/botamusique/music:/music
            - ../data/botamusique/config:/config
        cpus: 2    
```

### Self building the bot
After cloning the repository, use the `Dockerfile` file to build the image based on last commit.
```
docker build --tag algielen/botamusique -f Dockerfile .
```

The Dockerfile copies only explicit build inputs rather than the whole checkout.
`.dockerignore` also excludes `.env`, certificate/key files, local configuration,
and databases. Keep runtime secrets in mounted configuration or Docker/BuildKit
secrets, not in the build context. If an older image was built while a real `.env`
was present, rotate its credentials and rebuild the image.

### Environments Variables

Variables and CLI equivalent (see [CLI parameters wiki](https://github.com/algielen/botamusique/wiki/CLI-parameters)):
- `BAM_BANDWIDTH` = `--bandwidth`
- `BAM_DB` = `--db`
- `BAM_MUSIC_DB` = `--music-db`
- `BAM_MUMBLE_SERVER` = `--server`
- `BAM_MUMBLE_PASSWORD` = `--password`
- `BAM_MUMBLE_PORT` = `--port`
- `BAM_USER` = `--user`
- `BAM_TOKENS` = `--tokens`
- `BAM_CHANNEL` = `--channel`
- `BAM_CERTIFICATE` = `--cert`
- `BAM_VERBOSE` = `--verbose`
- `BAM_CONFIG_FILE` = `--config`
