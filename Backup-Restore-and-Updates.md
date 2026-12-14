# Backup, restore and updates

## Back up from the web interface

**Settings > Backup**:

- **Everything:** database and all files.
- **Metadata only:** titles, tags, transcripts, people, accounts and settings. Small and quick, but no media.

![Backup page](images/settings-backup.jpg)

**Automatic backups** run daily or weekly and keep the newest 7 (adjustable). Use **Check** to test one. Set
[`backup_dir`](Configuration#configtoml) to another disk: a backup on the same disk does not survive losing it.

> A backup contains password hashes, two-factor secrets, API keys and cookies. Keep it private.

## Back up from the command line

```bash
docker run --rm -v drollery-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/drollery-backup.tgz -C /data .
```

Check your volume's name with `docker volume ls`; with the cloned project it is `drollery_drollery-data`.

## Restore

**In the browser:** on a new Drollery without an account, the first page offers **Or restore a backup**.

![First-run page with restore](images/setup.jpg)

**On the server:**

```bash
docker compose run --rm -v "$PWD":/backup drollery python -m drollery restore /backup/drollery-backup.tgz
docker compose up -d
```

Add `--check` to only inspect a file. A restore never overwrites a library that has an account.

## Update

```bash
docker compose pull
docker compose up -d
```

With plain `docker run`:

```bash
docker pull ghcr.io/scriptknight-de/drollery:latest
docker rm -f drollery        # your data stays in the volume
docker run -d --name drollery --restart unless-stopped -p 8080:8080 -v drollery-data:/data \
  ghcr.io/scriptknight-de/drollery:latest
```

> **Using a local command AI model?** Since 0.31 a command model added in the web interface only runs with
> `allow_command_models = true`, see [AI setup](AI-Setup#add-a-model).

> **Coming from 0.23 or older?** Make a backup first. Version 0.24 moves your files into
> [readable folders](Files-on-Disk) at its first start, and older versions cannot find them afterwards.

> `docker compose down -v` deletes the volume **and your library**. Leave out `-v`.

## Move to another computer

Make a full backup, copy the file over, install Drollery there and restore.
