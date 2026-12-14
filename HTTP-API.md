# HTTP API

For scripts, the [browser extension](Browser-Extension) and the [Android app](Android-App). Create a key under **Settings > API keys** and send it with every request:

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
| `POST` | `/api/v1/items` | upload one file; `title`, `description`, `tags` and `people` may come with it |
| `POST` | `/api/v1/albums` | create an album or audiobook from audio files and/or ZIPs |
| `POST` | `/api/v1/movies` | add one video file as a movie, parody or synchro |
| `GET` | `/api/v1/albums/{id}/tracks` | the tracks of an album |
| `GET` `POST` | `/api/v1/boards` | list or create soundboards |
| `GET` `PATCH` `DELETE` | `/api/v1/boards/{id}` | one soundboard; `PATCH` renames it or sets its sounds in order (with `expected`, it answers 409 if the board was changed meanwhile) |
| `POST` | `/api/v1/ingest` | download a link |
| `POST` | `/api/v1/items/bulk` | one action for up to 500 items: tag, untag, add or remove people, start AI steps, delete |
| `POST` | `/api/v1/undo/{token}` | bring back what a bulk delete removed (for one minute) |
| `POST` | `/api/v1/items/{id}/process` | start transcribing or describing by hand |
| `POST` | `/api/v1/items/{id}/trim` | cut a clip or sound down to `start` .. `end` seconds, as a new item or in place of the original |
| `GET` `POST` | `/api/v1/items/{id}/lookup` | search the online details of an album or movie, and take them over |
| `GET` `PUT` `DELETE` | `/api/v1/items/{id}/card` | the card image: read where it comes from, cut the square, go back to automatic |
| `GET` | `/api/v1/items/{id}/frame?t=` | the still the card image is cut from |
| `POST` | `/api/v1/items/{id}/card/picture` | use an uploaded picture as the card image (an album's cover) |
| `POST` | `/api/v1/people` | create a person (all fields, and a picture from an address) |
| `GET` `PATCH` | `/api/v1/people/{id}` | read or change a person |
| `POST` | `/api/v1/people/{id}/picture` | set a person's picture from an uploaded file |
| `GET` | `/api/v1/tags?q=` | tag suggestions |
| `GET` | `/api/v1/people?q=` | people suggestions |
| `GET` `POST` | `/api/v1/items/{id}/shares` | list or create share links (for an album, also for one track) |
| `DELETE` | `/api/v1/shares/{id}` | remove a share link |
| `GET` | `/api/v1/jobs` | background queue |
| `POST` | `/api/v1/jobs/{id}/retry` | retry a failed or cancelled job |
| `GET` | `/media/{id}`, `/thumb/{id}` | the file and its thumbnail |

`kind` is `image`, `gif`, `video`, `audio`, `album` or `movie`. A viewer's key can only use `GET` (and cannot list share
links or use the online lookup). Request details are in [docs/api.md](https://github.com/ScriptKnight-de/drollery/blob/main/docs/api.md).
