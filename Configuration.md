# Configuration

Most things are set in [Settings](Settings). Two files cover the rest.

## `.env` (Docker)

Used by the project's Compose file. Copy `.env.example` to `.env`; every line is optional.

| Variable | What it does |
|---|---|
| `DROLLERY_PORT` | published port (default `8080`) |
| `DROLLERY_BIND` | address the port is published on (default `0.0.0.0`; `127.0.0.1` behind a local reverse proxy) |
| `DROLLERY_IMAGE` | image to pull, e.g. `ghcr.io/scriptknight-de/drollery:0.31.0` |
| `DROLLERY_SETUP_CODE` | choose your own first-run code |
| `DROLLERY_COOKIE_SECURE` | `1` when served over HTTPS. Not needed when a trusted proxy says so, or when you browse the https address set as public address |
| `FORWARDED_ALLOW_IPS` | address or network of your reverse proxy, see [Behind a reverse proxy](#behind-a-reverse-proxy) |
| `DROLLERY_PUBLIC_URL` | address used in share links (overrides the setting in the web interface) |
| `COMPOSE_PROFILES` | `whisper`, `ollama` or `whisper,ollama` |
| `WHISPER_MODEL`, `WHISPER_CPUS`, `WHISPER_MEM_LIMIT` | Whisper model and limits |
| `OLLAMA_CPUS`, `OLLAMA_MEM_LIMIT` | Ollama limits (default 4 cores, 4 GB) |

## Behind a reverse proxy

Drollery limits wrong sign-ins and unknown share links per visitor address, and marks its cookies Secure when the visit came
over https. A proxy hides both unless Drollery trusts what it says (`X-Forwarded-For` and `X-Forwarded-Proto`, which the proxy
has to send, together with the original `Host`):

```bash
FORWARDED_ALLOW_IPS=172.16.0.0/12   # a proxy on the same machine or in a Docker network
DROLLERY_BIND=127.0.0.1             # only for a proxy on the same machine: nobody else can reach the port
```

For a proxy on another machine, put that machine's address. Name only the proxy: whoever is trusted here can claim to be any
visitor, so never use `*` while the port is open to the network.

With an https public address set, signing in over plain http at that same host name does not work, because the cookie is
Secure. Other addresses, such as the server's local one, are not affected.

## `config.toml`

Created in the data volume at the first start. Edit it and restart:

```bash
docker compose cp drollery:/data/config.toml .
# edit config.toml
docker compose cp config.toml drollery:/data/config.toml
docker compose restart drollery
```

| Setting | Default | Meaning |
|---|---|---|
| `allow_command_models` | `false` | allow [AI models](AI-Setup) added in the web interface to be a command that Drollery runs; commands written in `config.toml` itself always run |
| `max_upload_mb` | 10240 | largest uploaded or downloaded file |
| `max_movie_mb` | 16384 | largest movie |
| `max_album_mb` | 2048 | all tracks of one album, and an unpacked ZIP |
| `max_album_tracks` | 500 | tracks per album |
| `metadata_lookup` | `true` | offer online lookups |
| `metadata_user_agent` | empty | name sent to lookup services |
| `worker_concurrency` | 1 | background jobs at once (1-8) |
| `job_max_attempts` | 3 | tries before a job fails |
| `fetch_timeout` | 900 | seconds for one link download |
| `fetch_max_files` | 4 | files kept from one gallery link |
| `backup_dir` | empty | folder for automatic backups (empty: `/data/backups`) |
| `allow_private_fetch` | `false` | allow links into private networks |
| `fetch_allow_hosts` | `[]` | allow only these private hosts |

## Fetching links from your own network

The server downloads the links you paste, so addresses in private networks are refused by default. To allow some:

```toml
fetch_allow_hosts = ["nas.lan", "10.0.0.0/24"]
```

`allow_private_fetch = true` switches the check off entirely.
