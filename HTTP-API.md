# HTTP API

For scripts, browser extensions and phone apps. Create a key under **Settings > API keys** and send it with every request:

```bash
curl -H "Authorization: Bearer $KEY" https://drollery.example.org/api/v1/me

# upload a file
curl -H "Authorization: Bearer $KEY" -F file=@funny.mp4 https://drollery.example.org/api/v1/items

# let the server fetch a link
curl -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/funny.mp4","tags":["cats"]}' https://drollery.example.org/api/v1/ingest
```

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/me` | check a key |
| `GET` | `/api/v1/items?q=&kind=&tag=&limit=&offset=` | search and list |
| `GET` `PATCH` `DELETE` | `/api/v1/items/{id}` | read, change, delete |
| `POST` | `/api/v1/items` | upload one file |
| `POST` | `/api/v1/albums` | create an album |
| `GET` | `/api/v1/albums/{id}/tracks` | the tracks of an album |
| `GET` `POST` | `/api/v1/boards` | list or create soundboards |
| `GET` `PATCH` `DELETE` | `/api/v1/boards/{id}` | one soundboard; `PATCH` renames it or sets its sounds in order |
| `POST` | `/api/v1/ingest` | download a link |
| `GET` | `/api/v1/tags?q=` | tag suggestions |
| `GET` | `/api/v1/people?q=` | people suggestions |
| `GET` `POST` | `/api/v1/items/{id}/shares` | list or create share links |
| `DELETE` | `/api/v1/shares/{id}` | remove a share link |
| `GET` | `/api/v1/jobs` | background queue |
| `POST` | `/api/v1/jobs/{id}/retry` | retry a failed job |
| `GET` | `/media/{id}`, `/thumb/{id}` | the file and its thumbnail |

`kind` is `image`, `gif`, `video`, `audio`, `album` or `movie`. A viewer's key can only use `GET` (and cannot list share
links). Request details are in [docs/api.md](https://forgejo.scriptknight.de/scriptknight/drollery/src/branch/main/docs/api.md).
