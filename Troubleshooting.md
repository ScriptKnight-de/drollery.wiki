# Troubleshooting

## I lost the setup code

`docker compose logs drollery`. It is printed at every start until an account exists.

## I can't sign in

Forgotten password or lost two-factor device:

```bash
docker compose exec drollery python -m drollery reset-admin
# with several accounts:
docker compose exec drollery python -m drollery reset-admin --user NAME
```

It prints a new password and turns two-factor off for that account. "Too many attempts": wait 15 minutes or restart the
container.

**Everybody is locked out at once** behind a reverse proxy: Drollery sees every visitor as the proxy. Name the proxy in
`FORWARDED_ALLOW_IPS`, see [Behind a reverse proxy](Configuration#behind-a-reverse-proxy).

**Signing in over plain http stopped working:** with an https public address set, use https at that host name, or the
server's local address.

## An upload or link failed

Open **Jobs**: the error is shown there, with a **Retry** button.

| Symptom | Likely cause |
|---|---|
| The link is refused | it points into your own network, see [Configuration](Configuration#fetching-links-from-your-own-network) |
| The site demands a login | add its [cookies](Settings#cookies) |
| A big upload never arrives | your reverse proxy limits request size or time |

## A video shows no picture

Press **Make browser-friendly copy** on its page.

## Messengers show only a bare link

The link must be reachable from the internet over https. Set the [public address](Settings#shares).

## "Send the file itself" is missing

It needs a phone browser that can share files, over **https**, and a file within the size limit.

## The Whisper model does not download

```bash
docker compose logs whisper-model
docker compose logs whisper
```

`404`: the name in `WHISPER_MODEL` does not exist. `500`: the container cannot reach `huggingface.co`, or cannot write to
its volume. `000`: the Whisper container is not running.

## Transcription is very slow

Whisper needs the CPU feature AVX2. On a virtual machine, set the CPU type to `host`.

## The online lookup cannot be reached

"Could not reach the lookup service (...)" means your **server** cannot reach MusicBrainz (albums) or TMDB/IMDb (movies). The
text in brackets says which host and what the network answered: `Name or service not known` is a name that does not resolve
(DNS), `ConnectTimeout` is a blocked connection (firewall or proxy), `refused` is a closed port. The web page, the
[Android app](Android-App) and the API all use the same lookup, so they fail together. Test from the container:

```bash
docker exec drollery python -c "import httpx;print(httpx.get('https://musicbrainz.org/ws/2/release?query=abbey&fmt=json').status_code)"
```

`200` means the container can reach it. Anything else is your network.

## The lookup says the service is busy

MusicBrainz limits requests. Wait a few seconds.

![Page not found](images/not-found.jpg)

A "Nothing here" page means the item was deleted or the address is mistyped.
