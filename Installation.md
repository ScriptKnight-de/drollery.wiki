# Installation

## What you need

- A computer or server with **Docker**. The image is built for ordinary PCs (`amd64`) and Raspberry Pis (`arm64`).
- Disk space for your media.
- Optional, for local AI: about 3 GB of free memory for Whisper, about 4 GB for Ollama.

## Option 1: one command

```bash
docker run -d --name drollery --restart unless-stopped -p 8080:8080 -v drollery-data:/data \
  ghcr.io/scriptknight-de/drollery:latest
docker logs drollery          # shows your one-time setup code
```

## Option 2: Docker Compose (recommended)

Save this as `compose.yml` in an empty folder:

```yaml
services:
  drollery:
    image: ghcr.io/scriptknight-de/drollery:latest
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - drollery-data:/data

volumes:
  drollery-data:
```

```bash
docker compose up -d
docker compose logs drollery  # shows your one-time setup code
```

## Option 3: the project's own Compose file

It adds hardening (read-only filesystem, no Linux capabilities), reads a `.env` file, and can start the optional AI
containers.

```bash
git clone https://forgejo.scriptknight.de/scriptknight/drollery.git
cd drollery
docker compose up -d          # add --build to build the image from this folder
docker compose logs drollery
```

## Image versions

| Tag | What you get |
|---|---|
| `latest` | the newest build of the main branch |
| `0.25.1` | exactly that release |
| `0.25` | the newest 0.25.x |

The same image is in the Forgejo registry as `forgejo.scriptknight.de/scriptknight/drollery`.

## Open it

Go to <http://localhost:8080>, or `http://<server-address>:8080` from another device, and continue with
[First setup](First-Setup).

## Optional: local AI containers

With the project's Compose file, add to `.env`:

```bash
COMPOSE_PROFILES=whisper          # speech-to-text
# COMPOSE_PROFILES=ollama         # naming and tagging
# COMPOSE_PROFILES=whisper,ollama # both
```

Then `docker compose up -d`, and follow [AI setup](AI-Setup).

## Reaching it from the internet (HTTPS)

Keep it on your home network, or put a reverse proxy with HTTPS in front of it. In that case:

1. Set `DROLLERY_COOKIE_SECURE=1`.
2. Set `DROLLERY_BIND=127.0.0.1` if the proxy runs on the same machine.
3. Let the proxy accept large request bodies and long requests, or big uploads will fail.
4. Enter your public address under **Settings › Shares**, so share links use it.

A minimal [Caddy](https://caddyserver.com) example:

```
drollery.example.org {
    reverse_proxy 127.0.0.1:8080
}
```

HTTPS is also what makes **Send the file itself** and the phone's share sheet available.
