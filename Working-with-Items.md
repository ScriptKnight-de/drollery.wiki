# Working with items

## The item page

On the left: the picture or player with its buttons. On the right: title, your tags, AI tags, details, the edit form and
the share panel.

![A picture's page](images/item-picture.jpg)

Click a picture to enlarge it. Videos have an **Enlarge** button; playback continues.

![Enlarged picture](images/item-enlarged.jpg)

## GIFs, clips and sounds

![A GIF](images/item-gif.jpg)

A clip shows its transcript when transcription is on:

![A clip with transcript](images/item-video.jpg)

![A sound](images/item-sound.jpg)

If you reload a video, movie or album page, playback continues at the same spot. Some browsers will not start sound by
themselves after a reload; press play.

**A video that will not play** (picture missing, "could not be decoded"): press **Make browser-friendly copy**. It converts
the file to H.264/AAC in the background. The original is never changed, and **Download** still gives the original.

## Editing

Change the title, description, [people and tags](People-and-Tags) in the edit box and press **Save**. Whatever is playing
keeps playing. AI tags are kept apart from yours: keep or remove them with one click.

## Cut a clip down

A clip or sound is often longer than it needs to be. Press **Cut** on its page: play it and press **Start here** and **End
here** where the part you want begins and ends (or type the times, such as `1:12.5`), press **Play the cut** to check it, then
**Cut**. The cut is made in the background (follow it under [Jobs](#background-jobs)) and appears in the library as a **new
item** with the same title (plus "(cut)"), description, tags and people.

Your original is never changed, unless you tick **Replace the original with the cut**: the original is then deleted when the
cut is done (it does not go to the one-minute undo), and the [soundboards](Library-and-Search) it was on get the cut instead.
A video is encoded again so the cut is exact, which takes a short while. Movies, albums and pictures cannot be cut.

![Cutting a clip](images/cut.jpg) The
[Android app](Android-App) and the [API](HTTP-API) can cut too.

## Card image

**Card image** decides what the card shows. For a clip or movie, scrub to a moment and crop it: whenever you jump to another
moment, the exact picture of it is shown, even when you did not press play. For a picture, drag and zoom; or upload your own
picture. **Reset to automatic** goes back. The Android app has the same.

![Choosing the card image](images/card-image.jpg)

## Deleting

**Delete** removes the item and its files. You have **one minute** to press **Undo**.

![Undo after deleting](images/delete-undo.jpg)

## Background jobs

Downloads, transcription, AI tagging and video conversion run in the background. **Jobs** in the header lists them with
the time each was added, started and finished, and how long it took. A failed job shows its error and can be retried.
Admins and editors can **cancel** a queued job, and a running download, conversion or cut.

![Background jobs](images/jobs.jpg)

Each item also has its own list, behind the **Background jobs** button, where you can run the AI steps again.

![Jobs of one item](images/item-jobs.jpg)

Finished jobs are cleared after 30 days. Failed jobs stay until you remove them.
