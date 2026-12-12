# Browser extension (Drollery Clipper)

The **Drollery Clipper** saves things from any web page straight into your library. It is a browser extension for
**Chrome** (and Edge, Brave and other Chromium browsers) and for **Firefox**. It talks only to your own Drollery with a
key; there is no other service in between and the developer collects no data.

## What it saves

- **Images, GIFs, video and sound** from the page: it lists what it finds as thumbnails and you pick one.
- **A link**: Drollery itself downloads the video, image or gallery behind the page address (see [Adding content](Adding-Content#links)).
- **YouTube**: a right-click on a video or its thumbnail saves the video. A **playlist** can be saved whole, each video as a
  download of its own.
- **A screenshot**: the visible part of the page, an area you drag, or the **full page** from top to bottom.
- **Selected text**: saved as a card picture, with the full text and its source in the description.

Before saving you can add a **title, description, tags and people**; tags and people are suggested from your library while
you type. It speaks English and German (the browser's own language decides).

## Install

Download the file for your browser from the releases page on
[GitHub](https://github.com/ScriptKnight-de/drollery-clipper/releases) or
[Forgejo](https://forgejo.scriptknight.de/scriptknight/drollery-clipper/releases):

| File | For |
|---|---|
| `drollery-clipper-chrome-<version>.crx` | Chrome, Edge, Brave |
| `drollery-clipper-chrome-<version>.zip` | the same files as a zip (what the Chrome Web Store takes) |
| `drollery-clipper-firefox-<version>.xpi` | Firefox 140 or newer, desktop |

- **Chrome, Edge, Brave:** open `chrome://extensions`, switch on *Developer mode* and drag the `.crx` onto the page. Chrome on
  Windows and macOS only installs a `.crx` that comes from the Web Store; there, unpack the `.zip` and use *Load unpacked*.
- **Firefox:** the `.xpi` is not signed by Mozilla, so the normal Firefox only loads it temporarily
  (`about:debugging#/runtime/this-firefox`, *Load Temporary Add-on*). Firefox Developer Edition, Nightly and ESR can run it
  permanently after you switch off `xpinstall.signatures.required` in `about:config`, or you can have Mozilla sign it as a free
  unlisted add-on.

## Connect it to your library

1. In Drollery open **Settings > API keys**, create a key of the kind *Browser extension* and copy it (it is shown once). See
   [Settings](Settings#api-keys).
2. In the extension's **options** enter the address of your Drollery and the key. Read what is sent, tick your agreement and
   save: nothing is sent without it. The browser asks once for permission to talk to that address.
3. The address must use `https://`. Plain `http://` works only for an address clearly in your own network; an address typed
   without either gets `https://`, or `http://` when it is local.

What the extension may do follows the role of the key's owner: with a [viewer](Users-and-Roles)'s key you can look but not
save. It needs **Drollery 0.10 or newer**.

## Use it

Click the toolbar button on a page. The popup has tabs for the media on the page, a link, a screenshot and selected text. Or
right-click an image, video, sound, link, selected text or the page and choose **Drollery > Save to Drollery** (saves at
once, with your default tags) or **Clip with details...**.

After saving, **Open in Drollery** goes to the tab where your Drollery is already open, and only opens a new one when there is
none.

### Full-page screenshots

The page is scrolled a screen at a time and the pictures are joined; afterwards it is put back where it was. Keep the tab in
front while it works; press **Esc** on the page to stop. The picture is at most 20,000 pixels tall and 60 million pixels in
all, and the window says when a page was cut. It scrolls the page itself, not a scrolling box inside it.

## When it does not work

- **"Could not reach ..."**: check the address (with `https://`), that the browser allowed access to it, and that the server
  is running. A viewer's key cannot save.
- **A link does not download:** see [Troubleshooting](Troubleshooting) and [Adding content](Adding-Content#links); the download
  runs on your server and shows up under [Jobs](Working-with-Items#background-jobs).
- **Privacy:** the extension reads a page only when you use it there. Details are in its
  [privacy policy](https://github.com/ScriptKnight-de/drollery-clipper/blob/main/PRIVACY.md).

The Android counterpart is the [Android app](Android-App).
