# Adding content

Drop files anywhere on the library page, click the upload zone, or paste a link. A panel shows what you picked and
suggests what it should become. You can change that before pressing **Add**.

## Files

![Choosing what files become](images/add-files.jpg)

| You add | It becomes |
|---|---|
| pictures, GIFs, clips, sounds | **separate items**, one per file |
| several audio files, or a ZIP | an **album or audiobook** (one card with a cover) |
| one video file | a clip, or a **movie, parody or synchro** (suggested from 300 MB) |

A progress bar shows speed and time left, and you can cancel. A file that is already in the library is not added twice.

Default limits: 10 GB per file, 16 GB per movie, 2 GB and 500 tracks per album. Change them in
[config.toml](Configuration). SVG pictures are refused on purpose, because they can carry scripts.

## Links

Paste a link: the **server** downloads it in the background. Direct file links work, most video sites (through
`yt-dlp`) and picture galleries (through `gallery-dl`).

![Adding a link](images/add-link.jpg)

Follow the download under [Jobs](Working-with-Items#background-jobs).

- A site that needs a sign-in (Instagram, age-restricted videos ...) needs your [cookies](Settings#cookies).
- Links into your own network (`localhost`, `192.168.x.x` ...) are refused unless you [allow them](Configuration#fetching-links-from-your-own-network).

## From your browser or phone

The [browser extension](Browser-Extension) saves from any web page, and the [Android app](Android-App) takes whatever you share
into it from other apps. Both send to your library with a key from **Settings > API keys**.

## Albums and audiobooks

There is also a full form, with title, artist, cover and the option to look the details up online:

![New album form](images/add-album.jpg)

## Movies

![New movie form](images/add-movie.jpg)

Choose *Movie*, *Parody* or *Synchro (dub)*. For the last two, fill in the **original film**.

More: [Albums, audiobooks and movies](Albums-Audiobooks-and-Movies).
