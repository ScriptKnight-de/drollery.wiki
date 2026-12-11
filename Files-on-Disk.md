# Your files on disk

Everything lives in the data volume (`/data`).

```text
/data
|-- library/                    your files, in readable folders
|   |-- Images/2026/Funny cat (12)/
|   |   |-- Funny cat.jpg
|   |   `-- metadata.json
|   |-- GIFs/ ...   Videos/ ...   Sounds/ ...
|   |-- Albums/The Jesters - Satire Hits (40)/
|   |   |-- 01 Opening Fanfare.mp3
|   |   |-- cover.jpg
|   |   `-- metadata.json
|   |-- Audiobooks/ ...
|   `-- Movies/ ...
|-- thumbs/  cards/  media/     previews, card pictures, portraits, converted copies
|-- backups/                    automatic backups
|-- drollery.db                 the database
`-- config.toml
```

- The number in brackets is the item's ID. Folder and file names follow the title.
- `metadata.json` holds title, description, tags, people, transcript and more, for you and for other programs.
- Drollery **writes** these files but never reads them back. Make changes in the web interface, and do not rename or move
  files in `library/` by hand.
