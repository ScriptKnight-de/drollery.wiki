# Settings

Open **Settings** in the header. Which tabs you see depends on your [role](Users-and-Roles).

The tabs are grouped into **Account**, **Library** and **Server**.

| Group | Tab | For | Who |
|---|---|---|---|
| Account | [Profile](#profile) | email, language | everyone |
| Account | [Security](#security) | password, two-factor, sessions | everyone |
| Account | [API keys](#api-keys) | apps and extensions | everyone |
| Account | [About](#about) | version | everyone |
| Library | [People](People-and-Tags#people) | creators | everyone (changes: editor) |
| Library | [Tags](People-and-Tags#managing-tags) | rename, merge, delete | editor |
| Library | [Duplicates](#duplicates) | find copies | editor |
| Library | [Shares](#shares) | all links | editor (address and limits: admin) |
| Server | [Users](#users) | accounts and roles | admin |
| Server | [AI models](#ai-models) | transcription and tagging | admin |
| Server | [Cookies](#cookies) | downloads that need a sign-in | admin |
| Server | [Backup](#backup) | download and automatic backups | admin |
| Server | [Online lookup](#online-lookup) | movie database keys | admin |
| Server | [Impressum and privacy notice](#impressum-and-privacy-notice) | legal pages | admin |

Small **?** symbols explain a setting when you hover over them.

![A help bubble](images/help-bubble.jpg)

## Profile

Your email (optional) and interface language.

![Profile](images/settings-profile.jpg)

## Security

Change your password (this signs out your other devices), set up [two-factor sign-in](First-Setup#3-turn-on-two-factor-sign-in-recommended),
create new backup codes, and see or end signed-in devices.

![Security](images/settings-security.jpg)

## Users

See [Users and roles](Users-and-Roles).

![Users](images/settings-users.jpg)

## API keys

One key per app or device, so you can revoke a single one. Choose its kind: *Browser extension* (for the [browser extension](Browser-Extension)), *Android app* (for the [Android app](Android-App)) or *Something else* (your own scripts). A key is shown **once**. It has the same rights as its owner. See [HTTP API](HTTP-API).

![API keys](images/settings-api-keys.jpg)

## AI models

Define models and assign them to jobs. Full guide: [AI setup](AI-Setup).

![AI models](images/settings-ai.jpg)

## Cookies

Some sites only deliver to signed-in visitors. Export your browser's cookies as a `cookies.txt` file (the page explains
how), choose the platform (YouTube, Instagram, TikTok, X, Facebook, Reddit and more) and paste them. Only that site's
cookies are kept, and each site can be removed on its own.

![Cookies](images/settings-cookies.jpg)

> Cookies are as good as your password for that site. Use a secondary account if you can.

## Backup

Download a backup or let Drollery make them automatically. See [Backup, restore and updates](Backup-Restore-and-Updates).

![Backup](images/settings-backup.jpg)

## Duplicates

**Search for duplicates** compares pictures, clips, sounds and albums by how they look or sound, for example the same
clip saved twice in different quality. Delete the copy you do not want, or press **These are not duplicates**. With a big
library, press the button again until everything has been checked. The comparison is a hint, so look before you delete.

![Duplicate finder](images/settings-duplicates.jpg)

## Shares

![Shares](images/settings-shares.jpg)

- **Public address:** what share links start with, for example `https://drollery.example.org`.
- **Size limits for messengers:** largest file for **Send the file itself** (default 64 MB) and largest animated GIF in
  a link preview (default 8 MB).
- **All share links:** copy or revoke; **Remove expired and revoked** tidies the list.

## Online lookup

Album lookup (MusicBrainz) needs no key. Movie lookup works without one in English; with a free **TMDB** key you get
details in your language, with an **OMDb** key plot and IMDb rating. The page explains how to get each.

![Online lookup](images/settings-lookup.jpg)

## Impressum and privacy notice

Plain-text legal pages, shown publicly only when switched on.

![Impressum settings](images/settings-impressum.jpg)
![Privacy notice settings](images/settings-privacy.jpg)

## About

![About](images/settings-about.jpg)
