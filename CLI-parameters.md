Run `uv run botamusique --help` from a source checkout for the current options.
For an installed wheel, use `botamusique --help` from its activated environment.

| Option | Purpose | Environment default |
| --- | --- | --- |
| `--config` | Configuration file (default `configuration.ini`) | `BAM_CONFIG_FILE` |
| `--db` | Settings database | `BAM_DB` |
| `--music-db` | Music library database | `BAM_MUSIC_DB` |
| `--lang` | Translation language | |
| `-q`, `--quiet` | Error logs only | |
| `-v`, `--verbose` | Debug logs | `BAM_VERBOSE` |
| `-s`, `--server` | Mumble hostname | `BAM_MUMBLE_SERVER` |
| `-u`, `--user` | Bot username | `BAM_USER` |
| `-P`, `--password` | Mumble server password | `BAM_MUMBLE_PASSWORD` |
| `-T`, `--tokens` | Comma-separated Mumble access tokens | `BAM_TOKENS` |
| `-p`, `--port` | Mumble port | `BAM_MUMBLE_PORT` |
| `-c`, `--channel` | Default channel | `BAM_CHANNEL` |
| `-C`, `--cert` | Bot certificate file | `BAM_CERTIFICATE` |
| `-b`, `--bandwidth` | Audio bandwidth | `BAM_BANDWIDTH` |

CLI values override environment defaults. `BAM_VERBOSE` enables verbosity whenever
it is present, even if its value is `false`. Unset it to disable that default.
The packaged entrypoint replaces the old top-level `mumbleBot.py` script.
