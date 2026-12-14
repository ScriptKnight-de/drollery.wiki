# Android app

**Drollery for Android** is the phone's way into your library: share things into it from any app, browse and play it, tidy
it up and clip what you find. It needs Android 8 or newer and talks only to your own Drollery with a key. No analytics and
no accounts with anyone.

| Library | An item | Dark |
|---|---|---|
| <img src="images/app-library.jpg" width="240" alt="The library"> | <img src="images/app-item.jpg" width="240" alt="One item"> | <img src="images/app-dark.jpg" width="240" alt="The library in dark mode"> |

## Install and connect

1. Download the APK from the releases page on [GitHub](https://github.com/ScriptKnight-de/drollery-android/releases) and install it. An update installs over
   the old version and keeps your settings.
2. In Drollery open **Settings > API keys** and create a key of the kind *Android app* (see [Settings](Settings#api-keys)).
3. In the app enter your server's address and the key. A password manager such as Bitwarden can fill both: the address as the
   user name, the key as the password.

The address must use `https://`. Plain `http://` is accepted only for a server in your own network. What the app may do follows
the role of the key's owner: a [viewer](Users-and-Roles)'s key can browse but not save.

## Share into Drollery

Choose **Clip to Drollery** in the share sheet of any app:

- **a web page**: like the [browser extension](Browser-Extension), the app shows the pictures, videos and sounds on it and you
  pick one or several (a Google Images link shows the full picture and what is on the page it came from). Or pick nothing and
  save the link, and your server downloads what is behind it (best for YouTube and other video sites);
- **pictures, videos and sounds**, one or many. Files Drollery cannot take (documents, SVG) are pointed out before anything is
  sent;
- **a post on X or Twitter, TikTok, Instagram, Vimeo or Reddit**: your server downloads the video or pictures of the post
  itself, so there is nothing to pick;
- **text**: saved as a card picture. In many apps you can select text and pick **Clip to Drollery** from its menu.

Add a title, description, tags and people before saving. The **+** button clips from inside the app: paste from the
clipboard, choose files, take a photo, or type a link or text.

| The + button | Pick from a page | Add the details |
|---|---|---|
| <img src="images/app-add.jpg" width="240" alt="The ways to clip from inside the app"> | <img src="images/app-share-page.jpg" width="240" alt="Pictures of a shared web page, two of them picked"> | <img src="images/app-share-details.jpg" width="240" alt="Saving a text with title, tags, description and people"> |

**Albums and movies.** Several audio files can be saved as one **album or audiobook** (artist and cover included); one video
as a **movie, parody or synchro** (with its original title). Afterwards the app offers the online search of the details
(MusicBrainz for albums, TMDB or IMDb for movies), the same as [on the web](Albums-Audiobooks-and-Movies).

## Browse and play

Search and filter by type. GIFs move in the library, and sounds play with one tap on their card. Pictures, GIFs and videos go
fullscreen (pinch to zoom a picture; a wide video turns the screen). A video's controls sit under the picture and never cover
it. Pull the library down at the top to refresh.

Albums and audiobooks play track after track, with previous and next. **Sound plays in the background**: it goes on when you
leave the app or lock the phone, with controls and cover on the lock screen, in the notification and on your headset. It pauses
for calls and when you unplug headphones. Videos pause when you leave.

**Soundboards** are in the menu at the top of the library: tap a pad to play its sound, tap again to stop. Press the pencil to
add sounds, drag them into order, rename or delete a board; or add a sound from its own page. Boards are shared with the web app.

| An album | A sound | A soundboard |
|---|---|---|
| <img src="images/app-album.jpg" width="240" alt="An album with its player and tracks"> | <img src="images/app-sound.jpg" width="240" alt="The page of a sound with its big button"> | <img src="images/app-soundboard.jpg" width="240" alt="A soundboard with six pads, one playing"> |

## Tidy up

- **Several at once:** press and hold a card to start picking, tap more, then tag them, add or remove people, start the AI
  steps or delete them (a delete can be undone for a minute).
- **Tags** are typed as labels with suggestions from your library. On an item's page, tap one of yours to take it off, or one of
  the AI's to keep it as yours.
- **People** are in the menu next to the soundboards. Create them with every field of the web form (alias, name, birthday,
  gender, link, picture), edit them later and add them to items. People show with a small portrait wherever they appear. See
  [People and tags](People-and-Tags).
- **Tasks** on an item's page start tagging and describing, transcribing, or the online search of an album's or movie's
  details. See [AI setup](AI-Setup).

| Several at once | Tags and people | A person |
|---|---|---|
| <img src="images/app-select.jpg" width="240" alt="Three cards picked in the library"> | <img src="images/app-tags.jpg" width="240" alt="Tags and people on the page of an item"> | <img src="images/app-people.jpg" width="240" alt="The form of a person with picture"> |

## Cut, card image and sharing

- **Cut** a clip or sound down to the part that matters: play it, take **Start here** and **End here** or drag the two ends,
  play the cut, and make it a new item with the same title, tags and people (or let it replace the original). See
  [Working with items](Working-with-Items#cut-a-clip-down).
- **Card image:** choose the picture an item shows in the library: a video frame (a slider picks the moment), a square cut from
  it, or your own picture. A picture that is not good enough is reset to automatic with one tap.
- **Share** the file itself to a messenger, or make a [share link](Sharing) for a time you choose. Every song of an album has
  its own share button. The **Open links** panel on an item's page lists the links that still work, with how often they were
  opened, and revokes any of them.

| Cut | Card image | Open links |
|---|---|---|
| <img src="images/app-cut.jpg" width="240" alt="Choosing the part of a sound to keep"> | <img src="images/app-card-image.jpg" width="240" alt="Choosing the square an item shows in the library"> | <img src="images/app-open-links.jpg" width="240" alt="The open links of an item"> |

## Make it yours

Under **Settings**: the **language** (as the phone, English or Deutsch), light, dark or like the phone, the three styles of the
web app (Playful, Plain, Pixel), ten highlight colours and small, medium or large cards. The app icon follows the phone's light
or dark theme. On Android 13 or newer the phone's own per-app language setting works too.

| Settings | Pixel style | Plain, small cards |
|---|---|---|
| <img src="images/app-settings.jpg" width="240" alt="Language and appearance settings"> | <img src="images/app-pixel.jpg" width="240" alt="The library in the Pixel style"> | <img src="images/app-plain.jpg" width="240" alt="The library in the Plain style with small cards"> |

## Which server version it needs

| Feature | Drollery |
|---|---|
| Albums and audiobooks, with their tracks | 0.26 |
| Soundboards | 0.28 |
| Several at once, tags, people, tasks, online search | 0.29 |
| Portraits of people, the full person form | 0.29.1 |
| Editing people | 0.29.2 |
| The list of open links, with the song a link is for | 0.29.3 |
| Cut, card image, making albums and movies | 0.30 |

The app says so when the server is too old for something you try.

Two safeguards, in app versions after 0.9.1, need **Drollery 0.31**: a soundboard that was changed somewhere else in the
meantime is not overwritten (the app says so and shows it as it is now), and title, tags and people travel with the file
itself, so they are not lost when the answer to an upload is. Older servers work as before.

## When it does not work

- **It cannot connect:** check the address (with `https://`) and the key; a key is shown only once, so make a new one if it was
  lost.
- **Online search says it could not reach the lookup service:** that is your *server* not reaching MusicBrainz or TMDB. See
  [Troubleshooting](Troubleshooting#the-online-lookup-cannot-be-reached).
- **A feature is missing or answers "needs a newer server":** update Drollery; see the table above and
  [Backup, restore and updates](Backup-Restore-and-Updates).

## Privacy

The app talks to your own Drollery server. When you share a web page into it, your phone also loads that page and its
pictures, so you can choose from them. The developer receives no data. The full text is in the privacy policy
([English](https://github.com/ScriptKnight-de/drollery-android/blob/main/PRIVACY.md),
[Deutsch](https://github.com/ScriptKnight-de/drollery-android/blob/main/PRIVACY.de.md)).

The browser counterpart is the [browser extension](Browser-Extension).
